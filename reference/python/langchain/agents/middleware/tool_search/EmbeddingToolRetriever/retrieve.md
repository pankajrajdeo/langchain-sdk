---
title: "retrieve"
description: "Return up to k scored tools closest in meaning to query, best first."
source: "https://reference.langchain.com/python/langchain/agents/middleware/tool_search/EmbeddingToolRetriever/retrieve"
category: "reference"
tags: [reference, langchain, agents, middleware, tool_search, embeddingtoolretriever, retrieve]
---

# retrieve

> **Method** in `langchain`

📖 [View in docs](https://reference.langchain.com/python/langchain/agents/middleware/tool_search/EmbeddingToolRetriever/retrieve)

Return up to `k` scored tools closest in meaning to `query`, best first.

## Signature

```python
retrieve(
    self,
    query: str,
    tools: Sequence[BaseTool],
    runtime: ToolRuntime,
) -> list[SearchHit]
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/46707462845632924d7f262f80ca8eac9cd3a557/libs/langchain_v1/langchain/agents/middleware/tool_search.py#L295)
