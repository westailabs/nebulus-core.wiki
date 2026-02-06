# Vector Client

The `VectorClient` wraps ChromaDB with a dual-mode interface supporting both HTTP connections (Linux/Docker) and embedded file storage (macOS).

## Overview

```python
from nebulus_core.vector.client import VectorClient

# HTTP mode (Prime - connects to ChromaDB Docker container)
client = VectorClient(settings={"mode": "http", "host": "localhost", "port": 8001})

# Embedded mode (Edge - local file storage)
client = VectorClient(settings={"mode": "embedded", "path": "storage/vectors"})
```

## Connection Modes

| Mode | Platform | How It Works | Best For |
|------|----------|-------------|----------|
| **HTTP** | Prime (Linux) | TCP to ChromaDB Docker container | Multi-service, shared access |
| **Embedded** | Edge (macOS) | Direct file I/O, no server | Single-machine, no Docker |

The mode is determined by the platform adapter's `chroma_settings` property.

## API Reference

### Constructor

```python
VectorClient(settings: dict)
```

Settings dict format:
- HTTP: `{"mode": "http", "host": "localhost", "port": 8001}`
- Embedded: `{"mode": "embedded", "path": "path/to/vectors"}`

### Collection Management

```python
# Create or get a collection
collection = client.get_or_create_collection("sales_data")

# List all collections
collections = client.list_collections()

# Delete a collection
client.delete_collection("sales_data")
```

### Adding Documents

```python
# Add documents with embeddings
client.add_documents(
    collection_name="sales_data",
    documents=["Customer bought Widget A for $1500", "..."],
    ids=["doc_1", "doc_2"],
    metadatas=[{"row": 1}, {"row": 2}],
)
```

### Querying

```python
# Semantic similarity search
results = client.query(
    collection_name="sales_data",
    query_texts=["high value customers"],
    n_results=10,
)
```

### Count

```python
count = client.count("sales_data")
print(f"Collection has {count} documents")
```

## Episodic Memory

The `episodic.py` module builds on VectorClient to provide episodic memory:

```python
from nebulus_core.vector.episodic import EpisodicMemory

memory = EpisodicMemory(vector_client=client)
memory.store_episode("User asked about Q1 sales figures")
similar = memory.recall("sales data questions", n_results=5)
```

## Usage with Platform Adapter

```python
from nebulus_core.vector.client import VectorClient
from nebulus_core.platform.registry import get_adapter

adapter = get_adapter()
client = VectorClient(settings=adapter.chroma_settings)
```

## Scaling

ChromaDB handles:
- Up to ~1M vector embeddings per collection
- Sub-second similarity search at this scale
- Automatic indexing and optimization

For Edge deployments on Mac mini M4 Pro with 48GB unified memory, expect comfortable operation with 500K+ embeddings.

## Testing

The `testing/fixtures.py` module provides a `MockVectorClient`:

```python
from nebulus_core.testing.fixtures import MockVectorClient

mock = MockVectorClient()
mock.add_documents("test", documents=["doc1"], ids=["1"])
results = mock.query("test", query_texts=["doc1"])
```

## Related Documentation

- [Platform Adapter Protocol](Platform-Adapter-Protocol)
- [Intelligence Layer](Intelligence-Layer)
- [LLM Client](LLM-Client)
- [Architecture Overview](Architecture-Overview)

---

**Last Updated**: February 6, 2026
**Version**: 0.1.0
