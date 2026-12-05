---
title: "yield_keys"
description: "Get an iterator over keys that match the given prefix."
source: "https://reference.langchain.com/python/langchain-core/stores/BaseStore/yield_keys"
category: "reference"
tags: [reference, langchain-core, stores, basestore, yield_keys]
---

# yield_keys

> **Method** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/stores/BaseStore/yield_keys)

Get an iterator over keys that match the given prefix.

## Signature

```python
yield_keys(
    self,
    *,
    prefix: str | None = None,
) -> Iterator[K] | Iterator[str]
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prefix` | `str \| None` | No | The prefix to match. (default: `None`) |

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/5069bb328ccc4fbb853ebd8c53556301f1274cf0/libs/core/langchain_core/stores.py#L136)
