---
title: "EmbeddingToolRetriever"
description: "Semantic search over tool names and descriptions."
source: "https://reference.langchain.com/python/langchain/agents/middleware/tool_search/EmbeddingToolRetriever"
category: "reference"
tags: [reference, langchain, agents, middleware, tool_search, embeddingtoolretriever]
---

# EmbeddingToolRetriever

> **Class** in `langchain`

📖 [View in docs](https://reference.langchain.com/python/langchain/agents/middleware/tool_search/EmbeddingToolRetriever)

Semantic search over tool names and descriptions.

Tool text is indexed by content, so different tools with the same name can
coexist. Shared stores must support lookup by ID and scored similarity search.
Results are filtered to the current catalog on the client. A shared store may
need repeated, increasingly large searches if many indexed tools aren't in
that catalog, so use separate stores for very large or disjoint catalogs.

## Signature

```python
EmbeddingToolRetriever(
    self,
    embeddings: Embeddings | None = None,
    *,
    vectorstore: VectorStore | None = None,
    k: int = 5,
    score_threshold: float | None = None,
)
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `embeddings` | `Embeddings \| None` | No | Model for the default in-memory vector store. Provide exactly one of `embeddings` or `vectorstore`. (default: `None`) |
| `vectorstore` | `VectorStore \| None` | No | A store configured to embed tool text and queries. (default: `None`) |
| `k` | `int` | No | Maximum number of tools to return. (default: `5`) |
| `score_threshold` | `float \| None` | No | Minimum score to return a tool. Use a store that returns higher scores for better matches when setting a threshold. (default: `None`) |

## Constructors

```python
__init__(
    self,
    embeddings: Embeddings | None = None,
    *,
    vectorstore: VectorStore | None = None,
    k: int = 5,
    score_threshold: float | None = None,
) -> None
```

| Name | Type |
|------|------|
| `embeddings` | `Embeddings \| None` |
| `vectorstore` | `VectorStore \| None` |
| `k` | `int` |
| `score_threshold` | `float \| None` |

## Properties

- `k`
- `score_threshold`

## Methods

- [`retrieve()`](https://reference.langchain.com/python/langchain/agents/middleware/tool_search/EmbeddingToolRetriever/retrieve)
- [`aretrieve()`](https://reference.langchain.com/python/langchain/agents/middleware/tool_search/EmbeddingToolRetriever/aretrieve)

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/46707462845632924d7f262f80ca8eac9cd3a557/libs/langchain_v1/langchain/agents/middleware/tool_search.py#L221)
