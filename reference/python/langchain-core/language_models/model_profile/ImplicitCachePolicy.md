---
title: "ImplicitCachePolicy"
description: "Provider-advertised automatic prompt caching, matching models.dev v2."
source: "https://reference.langchain.com/python/langchain-core/language_models/model_profile/ImplicitCachePolicy"
category: "reference"
tags: [reference, langchain-core, language_models, model_profile, implicitcachepolicy]
---

# ImplicitCachePolicy

> **Class** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/language_models/model_profile/ImplicitCachePolicy)

Provider-advertised automatic prompt caching, matching models.dev v2.

## Signature

```python
ImplicitCachePolicy()
```

## Extends

- `TypedDict`

## Constructors

```python
__init__(
    ttl: list[str],
    min_tokens: int,
)
```

| Name | Type |
|------|------|
| `ttl` | `list[str]` |
| `min_tokens` | `int` |

## Properties

- `ttl`
- `min_tokens`

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/5069bb328ccc4fbb853ebd8c53556301f1274cf0/libs/core/langchain_core/language_models/model_profile.py#L13)
