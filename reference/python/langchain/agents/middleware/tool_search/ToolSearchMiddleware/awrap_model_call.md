---
title: "awrap_model_call"
description: "Hide unloaded searchable tools and show loaded ones."
source: "https://reference.langchain.com/python/langchain/agents/middleware/tool_search/ToolSearchMiddleware/awrap_model_call"
category: "reference"
tags: [reference, langchain, agents, middleware, tool_search, toolsearchmiddleware, awrap_model_call]
---

# awrap_model_call

> **Method** in `langchain`

📖 [View in docs](https://reference.langchain.com/python/langchain/agents/middleware/tool_search/ToolSearchMiddleware/awrap_model_call)

Hide unloaded searchable tools and show loaded ones.

## Signature

```python
awrap_model_call(
    self,
    request: ModelRequest[ContextT],
    handler: Callable[[ModelRequest[ContextT]], Awaitable[ModelResponse[ResponseT]]],
) -> ModelResponse[ResponseT] | AIMessage
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/46707462845632924d7f262f80ca8eac9cd3a557/libs/langchain_v1/langchain/agents/middleware/tool_search.py#L862)
