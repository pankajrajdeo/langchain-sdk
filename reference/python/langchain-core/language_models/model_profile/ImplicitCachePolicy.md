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

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/7f785342578c8a3b0353fdf2fa25438c57c8f84c/libs/core/langchain_core/language_models/model_profile.py#L13)
