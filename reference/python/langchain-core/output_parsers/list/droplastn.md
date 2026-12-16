---
title: "droplastn"
description: "Drop the last n elements of an iterator."
source: "https://reference.langchain.com/python/langchain-core/output_parsers/list/droplastn"
category: "reference"
tags: [reference, langchain-core, output_parsers, list, droplastn]
---

# droplastn

> **Function** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/output_parsers/list/droplastn)

Drop the last `n` elements of an iterator.

## Signature

```python
droplastn(
    iter: Iterator[T],
    n: int,
) -> Iterator[T]
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `iter` | `Iterator[T]` | Yes | The iterator to drop elements from. |
| `n` | `int` | Yes | The number of elements to drop. |

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/7f785342578c8a3b0353fdf2fa25438c57c8f84c/libs/core/langchain_core/output_parsers/list.py#L23)
