---
title: "wrap_model_call"
description: "Check AI messages before they are streamed or written to state."
source: "https://reference.langchain.com/python/langchain/agents/middleware/pii/PIIMiddleware/wrap_model_call"
category: "reference"
tags: [reference, langchain, agents, middleware, pii, piimiddleware, wrap_model_call]
---

# wrap_model_call

> **Method** in `langchain`

📖 [View in docs](https://reference.langchain.com/python/langchain/agents/middleware/pii/PIIMiddleware/wrap_model_call)

Check AI messages before they are streamed or written to state.

## Signature

```python
wrap_model_call(
    self,
    request: ModelRequest[ContextT],
    handler: Callable[[ModelRequest[ContextT]], ModelResponse[ResponseT]],
) -> ModelResponse[ResponseT]
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `request` | `ModelRequest[ContextT]` | Yes | The model request. |
| `handler` | `Callable[[ModelRequest[ContextT]], ModelResponse[ResponseT]]` | Yes | Callback that runs the model. |

## Returns

`ModelResponse[ResponseT]`

The model response with PII handled according to strategy.

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/1203fe148d1cfbb3d2d1b98a3b3ea273ca22e17e/libs/langchain_v1/langchain/agents/middleware/pii.py#L998)
