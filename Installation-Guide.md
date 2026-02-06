# Installation Guide

How to install and set up Nebulus Core for development or as a dependency in platform projects.

## Prerequisites

- Python 3.10 or later
- Git
- pip (comes with Python)

## Standalone Installation

For contributing to nebulus-core itself:

```bash
# Clone the repository
git clone git@github.com:jlwestsr/nebulus-core.git
cd nebulus-core

# Create and activate virtual environment
python3 -m venv venv
source venv/bin/activate

# Install in editable mode with dev dependencies
pip install -e ".[dev]"
```

### Verify Installation

```bash
# Run tests
pytest

# Check linting
black --check src/ tests/
flake8 src/ tests/

# Verify CLI
nebulus --help
```

## As a Dependency (Platform Projects)

Platform projects install nebulus-core as an editable dependency for development:

```bash
# From your platform project directory
cd /path/to/nebulus-edge  # or nebulus-prime
pip install -e ../nebulus-core
```

For production deployments, platform projects reference nebulus-core via Git URL in their `requirements.txt`:

```
nebulus-core @ git+https://github.com/jlwestsr/nebulus-core.git@develop
```

## Development Dependencies

The `[dev]` extras include:

| Package | Purpose |
|---------|---------|
| pytest | Test runner |
| pytest-cov | Coverage reporting |
| black | Code formatter |
| flake8 | Linter |
| mypy | Type checking |

## Runtime Dependencies

| Package | Purpose |
|---------|---------|
| click | CLI framework |
| rich | Terminal formatting |
| httpx | HTTP client (LLM, API calls) |
| chromadb | Vector database |
| pydantic | Data validation |
| pandas | Data processing |
| sqlalchemy | SQL queries |
| networkx | Knowledge graph |
| beautifulsoup4 | HTML parsing |
| pyyaml | YAML configuration |

## Cross-Repo Development Workflow

When working on nebulus-core alongside a platform project:

```bash
# Terminal 1: nebulus-core
cd nebulus-core
source venv/bin/activate
# Make changes, run tests
pytest

# Terminal 2: platform project (e.g., nebulus-edge)
cd nebulus-edge
source venv/bin/activate
pip install -e ../nebulus-core  # Pick up latest core changes
pytest  # Test integration
```

Changes to nebulus-core are immediately visible in the platform project thanks to editable installs.

## Troubleshooting

### ChromaDB Installation Issues

ChromaDB has native dependencies that may require build tools:

```bash
# On macOS
xcode-select --install

# On Ubuntu/Debian
sudo apt-get install build-essential
```

### Python Version

Nebulus Core requires Python 3.10+ for union type syntax (`str | None`):

```bash
python3 --version  # Must be 3.10 or later
```

### Import Errors

If you see `ModuleNotFoundError: No module named 'nebulus_core'`:

```bash
# Ensure you're in the right venv
which python  # Should point to your venv

# Reinstall
pip install -e ".[dev]"
```

## Related Documentation

- [Architecture Overview](Architecture-Overview)
- [Contributing](Contributing)
- [Quick Start](Quick-Start)

---

**Last Updated**: February 6, 2026
**Version**: 0.1.0
