---
title: "aretrieve"
description: "Asynchronously index tools and return up to k scored matches."
source: "https://reference.langchain.com/python/langchain/agents/middleware/tool_search/EmbeddingToolRetriever/aretrieve"
category: "reference"
tags: [reference, langchain, agents, middleware, tool_search, embeddingtoolretriever, aretrieve]
---

# aretrieve

> **Method** in `langchain`

📖 [View in docs](https://reference.langchain.com/python/langchain/agents/middleware/tool_search/EmbeddingToolRetriever/aretrieve)

Asynchronously index tools and return up to `k` scored matches.

## Signature

```python
aretrieve(
    self,
    query: str,
    tools: Sequence[BaseTool],
    runtime: ToolRuntime,
) -> list[SearchHit]
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/46707462845632924d7f262f80ca8eac9cd3a557/libs/langchain_v1/langchain/agents/middleware/tool_search.py#L323)
