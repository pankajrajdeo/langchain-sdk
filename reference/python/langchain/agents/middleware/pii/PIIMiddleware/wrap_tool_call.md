---
title: "wrap_tool_call"
description: "Check a tool result before it is streamed or written to state."
source: "https://reference.langchain.com/python/langchain/agents/middleware/pii/PIIMiddleware/wrap_tool_call"
category: "reference"
tags: [reference, langchain, agents, middleware, pii, piimiddleware, wrap_tool_call]
---

# wrap_tool_call

> **Method** in `langchain`

📖 [View in docs](https://reference.langchain.com/python/langchain/agents/middleware/pii/PIIMiddleware/wrap_tool_call)

Check a tool result before it is streamed or written to state.

## Signature

```python
wrap_tool_call(
    self,
    request: ToolCallRequest,
    handler: Callable[[ToolCallRequest], ToolMessage | Command[Any]],
) -> ToolMessage | Command[Any]
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `request` | `ToolCallRequest` | Yes | The tool call request. |
| `handler` | `Callable[[ToolCallRequest], ToolMessage \| Command[Any]]` | Yes | Callback that runs the tool. |

## Returns

`ToolMessage | Command[Any]`

The tool result with PII handled according to strategy.

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/10e49245bf80fac129416d3857e21cc03abd7db8/libs/langchain_v1/langchain/agents/middleware/pii.py#L1013)
