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

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/452cf7cd7941c826eac700af27374650198dca13/libs/langgraph/langgraph/types.py#L320)
