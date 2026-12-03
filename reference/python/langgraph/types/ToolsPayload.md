---
title: "ToolsPayload"
description: "Type Alias in langgraph"
source: "https://reference.langchain.com/python/langgraph/types/ToolsPayload"
category: "reference"
tags: [reference, langgraph, types, toolspayload]
---

# ToolsPayload

> **Type Alias** in `langgraph`

📖 [View in docs](https://reference.langchain.com/python/langgraph/types/ToolsPayload)

Payload for a tool call event. Discriminate on `event`.

## Signature

```python
ToolsPayload = _ToolStartedPayload | _ToolOutputDeltaPayload | _ToolFinishedPayload | _ToolErrorPayload
```

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/c8a9bdda08070810f3f138f7d8f86236adc9a3bd/libs/langgraph/langgraph/types.py#L321)
