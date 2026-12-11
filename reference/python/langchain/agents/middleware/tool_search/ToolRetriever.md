---
title: "ToolRetriever"
description: "Ranks searchable tools for a query."
source: "https://reference.langchain.com/python/langchain/agents/middleware/tool_search/ToolRetriever"
category: "reference"
tags: [reference, langchain, agents, middleware, tool_search, toolretriever]
---

# ToolRetriever

> **Class** in `langchain`

📖 [View in docs](https://reference.langchain.com/python/langchain/agents/middleware/tool_search/ToolRetriever)

Ranks searchable tools for a query.

Thresholds, top-k and reranking belong here, not in the middleware. Optionally
implement `aretrieve(query, tools, runtime) -> list[SearchHit]` for native async
retrieval; otherwise the async search tool runs `retrieve` in an executor.

## Signature

```python
ToolRetriever()
```

## Extends

- `Protocol`

## Methods

- [`retrieve()`](https://reference.langchain.com/python/langchain/agents/middleware/tool_search/ToolRetriever/retrieve)

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/46707462845632924d7f262f80ca8eac9cd3a557/libs/langchain_v1/langchain/agents/middleware/tool_search.py#L100)
