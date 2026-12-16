---
title: "tags"
description: "Optional list of tags associated with the retriever."
source: "https://reference.langchain.com/python/langchain-core/retrievers/BaseRetriever/tags"
category: "reference"
tags: [reference, langchain-core, retrievers, baseretriever, tags]
---

# tags

> **Attribute** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/retrievers/BaseRetriever/tags)

Optional list of tags associated with the retriever.

These tags will be associated with each call to this retriever,
and passed as arguments to the handlers defined in `callbacks`.

You can use these to eg identify a specific instance of a retriever with its
use case.

## Signature

```python
tags: list[str] | None = None
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/7f785342578c8a3b0353fdf2fa25438c57c8f84c/libs/core/langchain_core/retrievers.py#L125)
