# LLM Client

The `LLMClient` provides an OpenAI-compatible HTTP client for communicating with any LLM inference backend. It is platform-agnostic — the platform adapter provides the endpoint URL.

## Overview

```python
from nebulus_core.llm.client import LLMClient

client = LLMClient(base_url="http://localhost:8080/v1")
```

The client talks to whichever endpoint the platform adapter provides:
- **Prime (Linux)**: TabbyAPI at `http://localhost:5000/v1`
- **Edge (macOS)**: MLX server at `http://localhost:8080/v1`
- **Any other**: Any OpenAI-compatible API

## API Reference

### Constructor

```python
LLMClient(base_url: str, timeout: float = 120.0)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `base_url` | `str` | (required) | Base URL of the inference server |
| `timeout` | `float` | `120.0` | Request timeout in seconds |

### chat()

Send a chat completion request.

```python
response = client.chat(
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "Hello!"},
    ],
    model="qwen3-coder-30b",
    temperature=0.7,
    max_tokens=500,
)
print(response)  # "Hello! How can I help you today?"
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `messages` | `list[dict]` | (required) | Message list with `role` and `content` |
| `model` | `str \| None` | `None` | Model identifier (uses server default if None) |
| `temperature` | `float` | `0.7` | Sampling temperature |
| `max_tokens` | `int \| None` | `None` | Maximum tokens to generate |

**Returns:** `str` — The assistant's response content.

**Raises:** `httpx.HTTPStatusError` if the request fails.

### list_models()

List available models on the inference server.

```python
models = client.list_models()
for model in models:
    print(f"{model['id']} - owned by {model['owned_by']}")
```

**Returns:** `list[dict]` — List of model info dicts with at least `id` and `owned_by`.

### health_check()

Check if the inference server is reachable.

```python
if client.health_check():
    print("Server is up")
else:
    print("Server is down")
```

**Returns:** `bool` — `True` if the server responds, `False` otherwise.

## Usage with Platform Adapter

The recommended pattern is to get the base URL from the platform adapter:

```python
from nebulus_core.llm.client import LLMClient
from nebulus_core.platform.registry import get_adapter

adapter = get_adapter()
client = LLMClient(base_url=adapter.llm_base_url)

response = client.chat(
    messages=[{"role": "user", "content": "What is 2+2?"}],
    model=adapter.default_model,
)
```

## Design Decisions

### Why httpx?

- Supports both sync and async HTTP
- Better timeout handling than `requests`
- Connection pooling built-in
- Type-safe response handling

### Why Not the openai Package?

The official `openai` Python package adds a heavy dependency tree. Since we only need `POST /chat/completions`, `GET /models`, and health checks, a thin `httpx` wrapper is simpler and more maintainable.

### Error Handling

The client deliberately raises `httpx.HTTPStatusError` for failed requests rather than catching and wrapping errors. This lets callers decide how to handle failures:

```python
import httpx

try:
    response = client.chat(messages=[...])
except httpx.HTTPStatusError as e:
    if e.response.status_code == 503:
        print("Model not loaded yet")
    else:
        raise
```

## Testing

The `testing/fixtures.py` module provides a `MockLLMClient` for tests:

```python
from nebulus_core.testing.fixtures import MockLLMClient

mock_client = MockLLMClient()
mock_client.set_response("Hello from mock!")

response = mock_client.chat(messages=[{"role": "user", "content": "Hi"}])
assert response == "Hello from mock!"
```

## Related Documentation

- [Platform Adapter Protocol](Platform-Adapter-Protocol)
- [Architecture Overview](Architecture-Overview)
- [Vector Client](Vector-Client)

---

**Last Updated**: February 6, 2026
**Version**: 0.1.0
