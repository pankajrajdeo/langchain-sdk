---
title: "aread"
description: "Async version of read using native store async methods."
source: "https://reference.langchain.com/python/deepagents/backends/store/StoreBackend/aread"
category: "reference"
tags: [reference, deepagents, backends, store, storebackend, aread]
---

# aread

> **Method** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/backends/store/StoreBackend/aread)

Async version of read using native store async methods.

This avoids sync calls in async context by using `store.aget` directly.

## Signature

```python
aread(
    self,
    file_path: str,
    offset: int = 0,
    limit: int = 2000,
) -> ReadResult
```

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/0fb1814ead47ad7323135a9eee05bfb30b89da1a/libs/deepagents/deepagents/backends/store.py#L422)
