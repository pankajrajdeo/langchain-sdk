---
title: "wrap_tool_call"
description: "Mark the executed tool's trace when the call came through dispatch."
source: "https://reference.langchain.com/python/langchain/agents/middleware/tool_search/ToolSearchMiddleware/wrap_tool_call"
category: "reference"
tags: [reference, langchain, agents, middleware, tool_search, toolsearchmiddleware, wrap_tool_call]
---

# wrap_tool_call

> **Method** in `langchain`

📖 [View in docs](https://reference.langchain.com/python/langchain/agents/middleware/tool_search/ToolSearchMiddleware/wrap_tool_call)

Mark the executed tool's trace when the call came through dispatch.

## Signature

```python
wrap_tool_call(
    self,
    request: ToolCallRequest,
    handler: Callable[[ToolCallRequest], ToolMessage | Command[Any]],
) -> ToolMessage | Command[Any]
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/10e49245bf80fac129416d3857e21cc03abd7db8/libs/langchain_v1/langchain/agents/middleware/tool_search.py#L887)
