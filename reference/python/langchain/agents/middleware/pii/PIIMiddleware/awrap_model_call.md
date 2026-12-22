---
title: "awrap_model_call"
description: "Async check AI messages before they are streamed or written to state."
source: "https://reference.langchain.com/python/langchain/agents/middleware/pii/PIIMiddleware/awrap_model_call"
category: "reference"
tags: [reference, langchain, agents, middleware, pii, piimiddleware, awrap_model_call]
---

# awrap_model_call

> **Method** in `langchain`

📖 [View in docs](https://reference.langchain.com/python/langchain/agents/middleware/pii/PIIMiddleware/awrap_model_call)

Async check AI messages before they are streamed or written to state.

## Signature

```python
awrap_model_call(
    self,
    request: ModelRequest[ContextT],
    handler: Callable[[ModelRequest[ContextT]], Awaitable[ModelResponse[ResponseT]]],
) -> ModelResponse[ResponseT]
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `request` | `ModelRequest[ContextT]` | Yes | The model request. |
| `handler` | `Callable[[ModelRequest[ContextT]], Awaitable[ModelResponse[ResponseT]]]` | Yes | Async callback that runs the model. |

## Returns

`ModelResponse[ResponseT]`

The model response with PII handled according to strategy.

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/1203fe148d1cfbb3d2d1b98a3b3ea273ca22e17e/libs/langchain_v1/langchain/agents/middleware/pii.py#L1022)
