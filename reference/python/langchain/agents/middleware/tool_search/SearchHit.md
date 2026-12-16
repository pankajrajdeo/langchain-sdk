---
title: "SearchHit"
description: "A matched tool with an optional retriever-specific score."
source: "https://reference.langchain.com/python/langchain/agents/middleware/tool_search/SearchHit"
category: "reference"
tags: [reference, langchain, agents, middleware, tool_search, searchhit]
---

# SearchHit

> **Class** in `langchain`

📖 [View in docs](https://reference.langchain.com/python/langchain/agents/middleware/tool_search/SearchHit)

A matched tool with an optional retriever-specific score.

## Signature

```python
SearchHit(
    self,
    tool: BaseTool,
    score: float | None = None,
)
```

## Constructors

```python
__init__(
    self,
    tool: BaseTool,
    score: float | None = None,
) -> None
```

| Name | Type |
|------|------|
| `tool` | `BaseTool` |
| `score` | `float \| None` |

## Properties

- `tool`
- `score`

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/10e49245bf80fac129416d3857e21cc03abd7db8/libs/langchain_v1/langchain/agents/middleware/tool_search.py#L92)
