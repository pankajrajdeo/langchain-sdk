---
title: "SearchableToolsFn"
description: "Type Alias in langchain"
source: "https://reference.langchain.com/python/langchain/agents/middleware/tool_search/SearchableToolsFn"
category: "reference"
tags: [reference, langchain, agents, middleware, tool_search, searchabletoolsfn]
---

# SearchableToolsFn

> **Type Alias** in `langchain`

📖 [View in docs](https://reference.langchain.com/python/langchain/agents/middleware/tool_search/SearchableToolsFn)

Sync or async lookup of searchable tools for the current agent run.

## Signature

```python
SearchableToolsFn: TypeAlias = Callable[[Mapping[str, Any], Runtime[ContextT]], Sequence[BaseTool] | Awaitable[Sequence[BaseTool]]]
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/1203fe148d1cfbb3d2d1b98a3b3ea273ca22e17e/libs/langchain_v1/langchain/agents/middleware/tool_search.py#L85)
