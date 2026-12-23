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

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/2d0dc8c66c5b11e74e58dbe7fa01a09b28158d26/libs/langgraph/langgraph/types.py#L320)
