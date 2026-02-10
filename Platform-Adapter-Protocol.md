# Platform Adapter Protocol

The `PlatformAdapter` protocol is the central abstraction that makes Nebulus Core platform-agnostic. Platform projects (Prime, Edge) implement this protocol to inject all platform-specific behavior.

## Protocol Definition

```python
from pathlib import Path
from typing import Protocol, runtime_checkable

@runtime_checkable
class PlatformAdapter(Protocol):
    """Interface that each platform project implements."""

    @property
    def platform_name(self) -> str:
        """Platform identifier, e.g. 'prime' or 'edge'."""
        ...

    @property
    def services(self) -> list[ServiceInfo]:
        """All services managed by this platform."""
        ...

    @property
    def llm_base_url(self) -> str:
        """OpenAI-compatible endpoint base URL."""
        ...

    @property
    def chroma_settings(self) -> dict:
        """ChromaDB connection config.

        Returns:
            For HTTP mode: {"mode": "http", "host": str, "port": int}
            For embedded mode: {"mode": "embedded", "path": str}
        """
        ...

    @property
    def default_model(self) -> str:
        """Default LLM model name for this platform."""
        ...

    @property
    def data_dir(self) -> Path:
        """Root directory for persistent data (graph, cache, etc.)."""
        ...

    def start_services(self) -> None:
        """Start all platform services."""
        ...

    def stop_services(self) -> None:
        """Stop all platform services."""
        ...

    def restart_services(self, service: str | None = None) -> None:
        """Restart one or all services."""
        ...

    def get_logs(self, service: str, follow: bool = False) -> None:
        """Stream logs for a service."""
        ...

    @property
    def mcp_settings(self) -> dict:
        """MCP server configuration overrides.

        Returns:
            Dict with optional keys: workspace_path, allowed_commands,
            server_name.
        """
        ...

    def platform_specific_commands(self) -> list:
        """Return additional Click commands for this platform."""
        ...
```

## ServiceInfo Model

```python
from pydantic import BaseModel

class ServiceInfo(BaseModel):
    """Describes a managed service."""
    name: str              # Service identifier
    port: int              # Port the service listens on
    health_endpoint: str   # URL path for health checks
    description: str       # Human-readable description
```

## Registration via Entry Points

Platform projects register their adapter in `pyproject.toml`:

```toml
[project.entry-points."nebulus.platform"]
prime = "nebulus_prime.adapter:PrimeAdapter"
```

```toml
[project.entry-points."nebulus.platform"]
edge = "nebulus_edge.adapter:EdgeAdapter"
```

The registry (`platform/registry.py`) discovers adapters at runtime using `importlib.metadata.entry_points()`.

## Platform Auto-Detection

The detection module (`platform/detection.py`) checks:

1. **Operating system**: `platform.system()` — `Darwin` (macOS) or `Linux`
2. **Architecture**: `platform.machine()` — `arm64` (Apple Silicon) or `x86_64`
3. **Entry points**: Which adapters are installed in the current environment

This allows `nebulus status` to work without configuration — it finds the right adapter automatically.

## Implementation Examples

### Prime Adapter (Linux)

```python
class PrimeAdapter:
    @property
    def platform_name(self) -> str:
        return "prime"

    @property
    def llm_base_url(self) -> str:
        return "http://localhost:5000/v1"  # TabbyAPI

    @property
    def chroma_settings(self) -> dict:
        return {"mode": "http", "host": "localhost", "port": 8001}

    @property
    def services(self) -> list[ServiceInfo]:
        return [
            ServiceInfo(
                name="tabbyapi",
                port=5000,
                health_endpoint="/health",
                description="TabbyAPI LLM inference (ExLlamaV2)",
            ),
            ServiceInfo(
                name="chromadb",
                port=8001,
                health_endpoint="/api/v1/heartbeat",
                description="ChromaDB vector database",
            ),
        ]

    @property
    def mcp_settings(self) -> dict:
        return {
            "workspace_path": Path("/workspace"),
            "server_name": "Black Box Tools",
        }
```

### Edge Adapter (macOS)

```python
class EdgeAdapter:
    @property
    def platform_name(self) -> str:
        return "edge"

    @property
    def llm_base_url(self) -> str:
        return "http://localhost:8080/v1"  # MLX server

    @property
    def chroma_settings(self) -> dict:
        return {"mode": "embedded", "path": "intelligence/storage/vectors"}

    @property
    def services(self) -> list[ServiceInfo]:
        return [
            ServiceInfo(
                name="nebulus-brain",
                port=8080,
                health_endpoint="/",
                description="MLX LLM inference server",
            ),
            ServiceInfo(
                name="nebulus-intelligence",
                port=8081,
                health_endpoint="/health",
                description="Data analytics service",
            ),
        ]
```

## ChromaDB Dual Mode

The adapter's `chroma_settings` property determines how ChromaDB connects:

| Mode | Platform | Connection | Use Case |
|------|----------|------------|----------|
| `http` | Prime (Linux) | TCP to Docker container | Shared, multi-service access |
| `embedded` | Edge (macOS) | Direct file access | Single-machine, no Docker |

The `VectorClient` reads this setting and configures ChromaDB accordingly.

## Design Decisions

### Why Protocols (not ABCs)?

Python's `Protocol` enables structural typing — an adapter doesn't need to inherit from anything. If it has the right methods and properties, it's a valid adapter. This keeps platform projects decoupled from core.

### Why Entry Points?

Entry points are the standard Python packaging mechanism for plugin discovery. They work across editable installs, wheels, and sdists without any path manipulation.

### Why runtime_checkable?

The `@runtime_checkable` decorator allows `isinstance()` checks, which the registry uses to validate discovered adapters before using them.

## Related Documentation

- [Architecture Overview](Architecture-Overview)
- [LLM Client](LLM-Client)
- [Vector Client](Vector-Client)
- [MCP Tool Server](MCP-Tool-Server)
- [Installation Guide](Installation-Guide)

---

**Last Updated**: February 9, 2026
**Version**: 0.1.0
