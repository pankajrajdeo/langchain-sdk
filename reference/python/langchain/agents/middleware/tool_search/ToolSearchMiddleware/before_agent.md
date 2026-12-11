---
title: "before_agent"
description: "Reload tools that earlier searches in the message history found."
source: "https://reference.langchain.com/python/langchain/agents/middleware/tool_search/ToolSearchMiddleware/before_agent"
category: "reference"
tags: [reference, langchain, agents, middleware, tool_search, toolsearchmiddleware, before_agent]
---

# before_agent

> **Method** in `langchain`

📖 [View in docs](https://reference.langchain.com/python/langchain/agents/middleware/tool_search/ToolSearchMiddleware/before_agent)

Reload tools that earlier searches in the message history found.

A run that starts from copied messages, such as a forked subagent, has the
search results but not the private record of what they loaded.

## Signature

```python
before_agent(
    self,
    state: ToolSearchState[ResponseT],
    runtime: Runtime[ContextT],
) -> dict[str, Any] | None
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/46707462845632924d7f262f80ca8eac9cd3a557/libs/langchain_v1/langchain/agents/middleware/tool_search.py#L829)
