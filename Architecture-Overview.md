# Architecture Overview

Nebulus Core follows a **shared core + platform adapter** pattern. It owns all platform-agnostic code while platform projects inject behavior through a well-defined adapter protocol.

## System Architecture

```
Platform Projects (Prime, Edge)
    |
    |  register adapters via entry points
    v
+---------------------------------------------------+
|                  nebulus-core                       |
|                                                    |
|  +----------+  +----------+  +---------------+    |
|  |   CLI    |  | Platform |  |  LLM Client   |    |
|  |  (Click) |  | Adapter  |  |  (httpx)      |    |
|  +----------+  | Protocol |  +---------------+    |
|                +----------+                        |
|  +----------+  +----------+  +---------------+    |
|  |  Vector  |  |  Memory  |  | Intelligence  |    |
|  | (Chroma) |  | (Graph)  |  |  (13 engines) |    |
|  +----------+  +----------+  +---------------+    |
|  +----------+                                      |
|  |   MCP    |  10 platform-agnostic tools           |
|  | (FastMCP)|  (filesystem, search, web, docs, sh) |
|  +----------+                                      |
|                                                    |
|  +--------------------------------------------+   |
|  |  Domain Templates (dealership, medical,     |   |
|  |  legal, accounting)                         |   |
|  +--------------------------------------------+   |
+---------------------------------------------------+
    ^                              ^
    |                              |
  Prime (Linux)               Edge (macOS)
  TabbyAPI + Docker            MLX + PM2
```

## Core Design Principles

1. **Platform-agnostic**: No Docker, MLX, Ollama, or platform-specific code in core
2. **Adapter injection**: All platform behavior provided through the `PlatformAdapter` protocol
3. **Entry point discovery**: Platform adapters registered via Python packaging entry points
4. **Dual-mode storage**: ChromaDB works in HTTP mode (Linux/Docker) or embedded mode (macOS)
5. **OpenAI compatibility**: LLM access through standard OpenAI-compatible HTTP endpoints

## Project Structure

```
src/nebulus_core/
+-- __init__.py              # Package version
+-- cli/
|   +-- main.py              # CLI entry point with platform auto-detection
|   +-- output.py            # Rich formatting helpers
|   +-- commands/
|       +-- services.py      # up, down, status, restart, logs
|       +-- models.py        # model list, model get
|       +-- memory.py        # memory status, memory consolidate
|       +-- tools.py         # tools start, tools list (MCP server)
+-- platform/
|   +-- base.py              # PlatformAdapter protocol + ServiceInfo
|   +-- detection.py         # OS/hardware auto-detection
|   +-- registry.py          # Adapter discovery via entry points
+-- llm/
|   +-- client.py            # OpenAI-compatible HTTP client (LLMClient)
+-- vector/
|   +-- client.py            # ChromaDB dual-mode wrapper (VectorClient)
|   +-- episodic.py          # Episodic memory layer
+-- memory/
|   +-- models.py            # Entity, Relation, MemoryItem, GraphStats
|   +-- graph_store.py       # NetworkX knowledge graph (GraphStore)
|   +-- consolidator.py      # LLM-powered memory consolidation
+-- mcp/
|   +-- config.py            # MCPConfig Pydantic model
|   +-- server.py            # create_server() factory
|   +-- tools/               # 5 tool modules (filesystem, search, web, documents, shell)
+-- intelligence/
|   +-- core/                # 13 engine modules
|   |   +-- orchestrator.py  # Workflow orchestration
|   |   +-- ingest.py        # Data ingestion (CSV, multi-source)
|   |   +-- classifier.py    # Domain classification
|   |   +-- pii.py           # PII detection
|   |   +-- security.py      # Security utilities
|   |   +-- sql_engine.py    # SQLite semantic queries
|   |   +-- vector_engine.py # ChromaDB semantic search
|   |   +-- insights.py      # Statistical analysis
|   |   +-- scoring.py       # Entity scoring/ranking
|   |   +-- refinement.py    # LLM-powered refinement
|   |   +-- feedback.py      # User feedback tracking
|   |   +-- knowledge.py     # Knowledge management
|   |   +-- audit.py         # Audit logging
|   +-- templates/           # Vertical domain templates
|       +-- base.py
|       +-- dealership/
|       +-- medical/
|       +-- legal/
+-- testing/
    +-- fixtures.py          # Mock fixtures (LLMClient, VectorClient, Adapter)
    +-- factories.py         # Test factories (Entity, Relation, MemoryItem)
```

## Module Interactions

### Data Flow: Query Processing

```
User Question
    |
    v
CLI / API Layer
    |
    v
Intelligence Orchestrator
    |
    +---> Classifier (domain detection)
    +---> PII Detector (compliance check)
    +---> SQL Engine (structured queries)
    +---> Vector Engine (semantic search via ChromaDB)
    +---> Insights Engine (statistical analysis)
    +---> Scoring Engine (entity ranking)
    +---> Refinement Engine (LLM-powered enhancement)
    |
    v
Response (enriched with domain context)
```

### Data Flow: Ingestion

```
CSV Upload
    |
    v
DataIngestor
    +---> Schema detection (column types, names)
    +---> PII scan (email, SSN, credit cards, phone)
    +---> SQLite storage (structured data)
    +---> Vector embeddings (ChromaDB)
    +---> Audit logging (compliance trail)
    |
    v
Ready for queries
```

### Platform Resolution

```
nebulus CLI invoked
    |
    v
Platform Detection (detection.py)
    +---> Check OS (Darwin = macOS, Linux)
    +---> Check architecture (ARM64 = Apple Silicon)
    |
    v
Adapter Registry (registry.py)
    +---> Scan entry points ("nebulus.platform")
    +---> Load matching adapter class
    |
    v
PlatformAdapter instance
    +---> llm_base_url (where to send inference requests)
    +---> chroma_settings (how to connect to vectors)
    +---> services (what to manage)
    +---> data_dir (where to store persistent data)
```

## Key Abstractions

### PlatformAdapter Protocol

The central abstraction. See [Platform Adapter Protocol](Platform-Adapter-Protocol) for full details.

Properties: `platform_name`, `services`, `llm_base_url`, `chroma_settings`, `default_model`, `data_dir`, `mcp_settings`
Methods: `start_services()`, `stop_services()`, `restart_services()`, `get_logs()`, `platform_specific_commands()`

### ServiceInfo Model

Pydantic model describing a managed service:

```python
class ServiceInfo(BaseModel):
    name: str              # e.g. "nebulus-brain"
    port: int              # e.g. 8080
    health_endpoint: str   # e.g. "/"
    description: str       # e.g. "LLM inference server"
```

### Intelligence Engines

13 specialized engines, each handling one aspect of data processing. All are platform-agnostic — they operate on data without caring how it was ingested or where the LLM lives.

### Domain Templates

YAML-driven configuration for industry verticals. Templates define:
- Domain-specific terminology
- PII patterns relevant to the vertical
- Question classification rules
- Knowledge base schemas

## Related Documentation

- [Platform Adapter Protocol](Platform-Adapter-Protocol)
- [Intelligence Layer](Intelligence-Layer)
- [LLM Client](LLM-Client)
- [Vector Client](Vector-Client)
- [MCP Tool Server](MCP-Tool-Server)
- [Installation Guide](Installation-Guide)

---

**Last Updated**: February 9, 2026
**Version**: 0.1.0
