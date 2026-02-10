# Nebulus Core Wiki

Welcome to the **Nebulus Core** documentation. Nebulus Core is the shared Python library powering the entire Nebulus AI ecosystem.

**Core principle:** Platform-agnostic. No Docker, no MLX, no Ollama. All platform behavior is injected through adapters.

## What is Nebulus Core?

Nebulus Core provides the foundational modules used by all Nebulus platform and application projects:

- **Platform Adapter Protocol** - Pluggable interface for platform-specific behavior
- **CLI Framework** - Click + Rich command-line interface with auto-detection
- **LLM Client** - OpenAI-compatible HTTP client for any inference backend
- **Vector Storage** - ChromaDB dual-mode wrapper (HTTP + embedded)
- **Memory System** - Knowledge graph with NetworkX + JSON persistence
- **Intelligence Layer** - 13 specialized engines for data processing and analysis
- **Domain Templates** - Vertical industry templates (medical, legal, dealership, accounting)
- **MCP Tool Server** - Platform-agnostic MCP tools (filesystem, search, web, documents, shell)
- **Audit Logging** - HIPAA-compliant audit trail with SQLite storage

## Quick Links

### Getting Started
- [Installation Guide](Installation-Guide)
- [Quick Start](Quick-Start)
- [Cross-Repo Development](Cross-Repo-Development)

### Architecture
- [Architecture Overview](Architecture-Overview)
- [Platform Adapter Protocol](Platform-Adapter-Protocol)
- [Intelligence Layer](Intelligence-Layer)

### API Reference
- [LLM Client](LLM-Client)
- [Vector Client](Vector-Client)
- [MCP Tool Server](MCP-Tool-Server)
- [Audit Logger](Audit-Logger)
- [Memory System](Memory-System)

### Domain Templates
- [Template System](Template-System)
- [Medical Template](Medical-Template)
- [Legal Template](Legal-Template)
- [Dealership Template](Dealership-Template)

### Development
- [Contributing](Contributing)
- [Testing](Testing)
- [Code Style](Code-Style)

## Ecosystem

Nebulus Core is consumed by these platform projects:

| Project | Platform | Inference | Description |
|---------|----------|-----------|-------------|
| [Nebulus Prime](https://github.com/jlwestsr/nebulus-prime) | Linux | TabbyAPI + ExLlamaV2 (NVIDIA GPU) | Docker Compose deployment |
| [Nebulus Edge](https://github.com/jlwestsr/nebulus-edge) | macOS | MLX (Apple Silicon) | Bare-metal PM2 deployment |
| [Nebulus Gantry](https://github.com/jlwestsr/nebulus-gantry) | Linux | (via Prime) | Full-stack React/FastAPI chat UI |
| [Nebulus Atom](https://github.com/jlwestsr/nebulus-atom) | Any | (via platform) | Autonomous AI engineer CLI |

## Technology Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| CLI | Click + Rich | Command framework and formatted output |
| LLM | httpx | OpenAI-compatible HTTP client |
| Vectors | ChromaDB | Dual-mode (HTTP + embedded) vector storage |
| Graph | NetworkX | Knowledge graph with JSON persistence |
| Models | Pydantic | Data validation and serialization |
| Data | Pandas + SQLAlchemy | Data processing and SQL queries |
| Parsing | BeautifulSoup4 + PyYAML | HTML and config file parsing |
| MCP | FastMCP + selectolax | MCP tool server and HTML parsing |
| Audit | SQLite | Compliance-ready audit logging |
| Testing | pytest | Unit and integration tests |

---

**Last Updated**: February 9, 2026
**Version**: 0.1.0
