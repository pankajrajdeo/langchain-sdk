---
title: "BM25ToolRetriever"
description: "Keyword search over tool names, descriptions, argument names and MCP server names."
source: "https://reference.langchain.com/python/langchain/agents/middleware/tool_search/BM25ToolRetriever"
category: "reference"
tags: [reference, langchain, agents, middleware, tool_search, bm25toolretriever]
---

# BM25ToolRetriever

> **Class** in `langchain`

📖 [View in docs](https://reference.langchain.com/python/langchain/agents/middleware/tool_search/BM25ToolRetriever)

Keyword search over tool names, descriptions, argument names and MCP server names.

All of a tool's text is scored as one document. An exact name match ranks first.

## Signature

```python
BM25ToolRetriever(
    self,
    *,
    k: int = 5,
)
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `k` | `int` | No | Maximum number of tools to return. Every returned tool is loaded for the rest of the thread, so keep it small. (default: `5`) |

## Constructors

```python
__init__(
    self,
    *,
    k: int = 5,
) -> None
```

| Name | Type |
|------|------|
| `k` | `int` |

## Properties

- `k`

## Methods

- [`retrieve()`](https://reference.langchain.com/python/langchain/agents/middleware/tool_search/BM25ToolRetriever/retrieve)

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/46707462845632924d7f262f80ca8eac9cd3a557/libs/langchain_v1/langchain/agents/middleware/tool_search.py#L185)
