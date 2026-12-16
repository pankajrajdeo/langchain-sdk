---
title: "batch_iterate"
description: "Utility batching function."
source: "https://reference.langchain.com/python/langchain-core/utils/iter/batch_iterate"
category: "reference"
tags: [reference, langchain-core, utils, iter, batch_iterate]
---

# batch_iterate

> **Function** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/utils/iter/batch_iterate)

Utility batching function.

## Signature

```python
batch_iterate(
    size: int | None,
    iterable: Iterable[T],
) -> Iterator[list[T]]
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `size` | `int \| None` | Yes | The size of the batch.  If `None`, returns a single batch. |
| `iterable` | `Iterable[T]` | Yes | The iterable to batch. |

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/7f785342578c8a3b0353fdf2fa25438c57c8f84c/libs/core/langchain_core/utils/iter.py#L206)
