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

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/81934f246e3dc226f68f247e7c1b400cf7495d10/libs/core/langchain_core/language_models/model_profile.py#L13)
