---
title: "send_command"
description: "POST a command. Returns the response JSON, or None for 202/204."
source: "https://reference.langchain.com/python/langgraph-sdk/stream/transport/http/ProtocolSseTransport/send_command"
category: "reference"
tags: [reference, langgraph-sdk, stream, transport, http, protocolssetransport, send_command]
---

# send_command

> **Method** in `langgraph_sdk`

📖 [View in docs](https://reference.langchain.com/python/langgraph-sdk/stream/transport/http/ProtocolSseTransport/send_command)

POST a command. Returns the response JSON, or `None` for 202/204.

## Signature

```python
send_command(
    self,
    command: dict[str, Any],
) -> dict[str, Any] | None
```

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/288f4046d72b2af31b1c5a9b3b8f5ce6a97ed0db/libs/sdk-py/langgraph_sdk/stream/transport/http.py#L64)
