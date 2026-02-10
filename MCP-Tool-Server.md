# MCP Tool Server

The `nebulus_core.mcp` module provides a platform-agnostic [Model Context Protocol](https://modelcontextprotocol.io/) tool server. It exposes 10 tools that any platform project can assemble into a running server with platform-specific configuration.

## Overview

The MCP server was originally built into nebulus-prime with hardcoded Docker paths (`/workspace`) and hostnames (`chromadb`). The core migration extracted the platform-agnostic tool logic into `nebulus_core.mcp` so that Edge, Atom, and any future platform can reuse the same tools.

**What migrated to core:** 10 tools (filesystem, web search, code search, web scraping, PDF/DOCX parsing, shell execution), server factory, config model.

**What stays in Prime:** Scheduler tools (3), LTM REST API, task management REST API, web dashboard, Docker config.

## Architecture

```
Platform Project (Prime, Edge, etc.)
    |
    |  provides MCPConfig (workspace_path, security settings)
    v
+--------------------------------------------------+
|              nebulus_core.mcp                      |
|                                                   |
|  MCPConfig -----> create_server()                 |
|                       |                           |
|                       v                           |
|                   FastMCP instance                |
|                       |                           |
|       +------+--------+--------+------+           |
|       |      |        |        |      |           |
|       v      v        v        v      v           |
|   filesystem search   web   documents shell       |
|   (4 tools) (2 tools)(1 tool)(2 tools)(1 tool)    |
+--------------------------------------------------+
    |
    v
  Platform adds its own tools on top (e.g. scheduler)
```

## Quick Start

```python
from pathlib import Path
from nebulus_core.mcp import MCPConfig, create_server

# Create with custom workspace
config = MCPConfig(workspace_path=Path("/my/workspace"))
mcp = create_server(config)

# Get a Starlette ASGI app
app = mcp.sse_app()

# Or run directly
import uvicorn
uvicorn.run(app, host="0.0.0.0", port=8002)
```

## CLI Commands

```bash
# Start the MCP tool server (reads config from platform adapter)
nebulus tools start [--host 0.0.0.0] [--port 8002]

# List all registered tools
nebulus tools list
```

The `start` command reads `mcp_settings` from the active platform adapter to configure workspace paths and security settings.

## MCPConfig

The `MCPConfig` Pydantic model centralizes all server configuration:

```python
class MCPConfig(BaseModel):
    server_name: str = "Nebulus Tools"
    workspace_path: Path = Path.cwd()
    allowed_commands: set[str] = {"ls", "grep", "cat", "find", "pytest", "git", "echo", "pwd", "tree"}
    blocked_operators: set[str] = {">", ">>", "&", "|", ";", "`", "$("}
    command_timeout: int = 30
    google_api_key: str | None = None
    google_cse_id: str | None = None
```

| Field | Purpose | Default |
|-------|---------|---------|
| `server_name` | Display name for the MCP server | `"Nebulus Tools"` |
| `workspace_path` | Root directory for all file operations | Current working directory |
| `allowed_commands` | Shell commands permitted by `run_command` | 9 safe commands |
| `blocked_operators` | Shell operators blocked for security | Redirects, pipes, subshells |
| `command_timeout` | Max seconds for subprocess execution | 30 |
| `google_api_key` | Optional Google Custom Search API key | `None` |
| `google_cse_id` | Optional Google Custom Search Engine ID | `None` |

## Tools Reference

### Filesystem Tools (`tools/filesystem.py`)

| Tool | Description |
|------|-------------|
| `list_directory(path)` | List contents of a directory in the workspace |
| `read_file(path)` | Read file content (UTF-8) |
| `write_file(path, content)` | Write content to a file (creates parent dirs) |
| `edit_file(path, target_text, replacement_text)` | Replace first occurrence of text in a file |

All filesystem tools validate paths against `config.workspace_path` to prevent directory traversal attacks.

### Search Tools (`tools/search.py`)

| Tool | Description |
|------|-------------|
| `search_web(query, max_results, engine)` | Web search via DuckDuckGo (default) or Google |
| `search_code(query, path)` | Grep-based code search within the workspace |

**Search backends** (in priority order):
1. DuckDuckGo (default, no API key needed)
2. Google Custom Search API (requires `google_api_key` + `google_cse_id`)
3. Google scraper fallback (automatic if DDG returns no results)

Google dependencies are optional: `pip install nebulus-core[google]`

### Web Tool (`tools/web.py`)

| Tool | Description |
|------|-------------|
| `scrape_url(url)` | Fetch and parse webpage text content (async) |

Uses `httpx.AsyncClient` with `selectolax` HTML parsing. Removes `<script>` and `<style>` tags, collapses whitespace.

### Document Tools (`tools/documents.py`)

| Tool | Description |
|------|-------------|
| `read_pdf(path)` | Extract text from a PDF file |
| `read_docx(path)` | Extract text from a DOCX file |

### Shell Tool (`tools/shell.py`)

| Tool | Description |
|------|-------------|
| `run_command(command)` | Execute a safe shell command in the workspace |

**Security model:**
1. Check for blocked operators in the raw command string
2. Parse command with `shlex.split()` to extract the binary name
3. Verify binary is in `config.allowed_commands`
4. Execute with `subprocess.run()` in `config.workspace_path` with timeout

## Module Structure

```
src/nebulus_core/mcp/
+-- __init__.py          # Public API: create_server, MCPConfig
+-- config.py            # MCPConfig Pydantic model
+-- server.py            # create_server() factory
+-- tools/
    +-- __init__.py      # ALL_MODULES list for registration
    +-- filesystem.py    # list_directory, read_file, write_file, edit_file
    +-- search.py        # search_web, search_code
    +-- web.py           # scrape_url
    +-- documents.py     # read_pdf, read_docx
    +-- shell.py         # run_command
```

## Platform Integration

Platform adapters provide MCP configuration via the `mcp_settings` property:

```python
class PrimeAdapter:
    @property
    def mcp_settings(self) -> dict:
        return {
            "workspace_path": Path("/workspace"),
            "server_name": "Black Box Tools",
        }
```

```python
class EdgeAdapter:
    @property
    def mcp_settings(self) -> dict:
        return {
            "workspace_path": Path.home() / "projects",
            "server_name": "Edge Tools",
        }
```

The CLI `nebulus tools start` command reads these settings and constructs `MCPConfig` automatically.

## Extending with Platform-Specific Tools

Platform projects import `create_server()` and add their own tools on top:

```python
from nebulus_core.mcp import create_server, MCPConfig

config = MCPConfig(workspace_path=Path("/workspace"), server_name="Black Box Tools")
mcp = create_server(config)

# Add Prime-specific scheduler tools
@mcp.tool()
def schedule_task(title: str, prompt: str, schedule_cron: str) -> str:
    """Schedule a recurring task."""
    return scheduler.add_task(title, prompt, schedule_cron)

app = mcp.sse_app()
# Add REST routes, dashboard, etc.
```

## Dependencies

**Required** (added to nebulus-core):
- `mcp[cli]` — FastMCP server framework
- `selectolax` — Fast HTML parsing
- `pypdf` — PDF text extraction
- `python-docx` — DOCX text extraction
- `duckduckgo-search` — Web search
- `uvicorn` — ASGI server

**Optional** (`pip install nebulus-core[google]`):
- `google-api-python-client` — Google Custom Search API
- `googlesearch-python` — Google scraper fallback

## Related Documentation

- [Architecture Overview](Architecture-Overview)
- [Platform Adapter Protocol](Platform-Adapter-Protocol)
- [Installation Guide](Installation-Guide)

---

**Last Updated**: February 9, 2026
**Version**: 0.1.0
