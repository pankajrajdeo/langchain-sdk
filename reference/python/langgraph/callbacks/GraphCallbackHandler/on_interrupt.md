---
title: "on_interrupt"
description: "Run when graph execution pauses due to one or more interrupts."
source: "https://reference.langchain.com/python/langgraph/callbacks/GraphCallbackHandler/on_interrupt"
category: "reference"
tags: [reference, langgraph, callbacks, graphcallbackhandler, on_interrupt]
---

# on_interrupt

> **Method** in `langgraph`

📖 [View in docs](https://reference.langchain.com/python/langgraph/callbacks/GraphCallbackHandler/on_interrupt)

Run when graph execution pauses due to one or more interrupts.

## Signature

```python
on_interrupt(
    self,
    event: GraphInterruptEvent,
) -> Any
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `event` | `GraphInterruptEvent` | Yes | Interrupt lifecycle event payload. |

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/7c7d5cb3ea9da0a83685cc9be6e73799470afe1c/libs/langgraph/langgraph/callbacks.py#L99)
