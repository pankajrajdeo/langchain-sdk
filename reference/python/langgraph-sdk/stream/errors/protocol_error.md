---
title: "protocol_error"
description: "Build the error for a protocol {\"type\": \"error\"} envelope."
source: "https://reference.langchain.com/python/langgraph-sdk/stream/errors/protocol_error"
category: "reference"
tags: [reference, langgraph-sdk, stream, errors, protocol_error]
---

# protocol_error

> **Function** in `langgraph_sdk`

📖 [View in docs](https://reference.langchain.com/python/langgraph-sdk/stream/errors/protocol_error)

Build the error for a protocol `{"type": "error"}` envelope.

## Signature

```python
protocol_error(
    response: dict[str, Any],
) -> RuntimeError
```

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/288f4046d72b2af31b1c5a9b3b8f5ce6a97ed0db/libs/sdk-py/langgraph_sdk/stream/errors.py#L11)
