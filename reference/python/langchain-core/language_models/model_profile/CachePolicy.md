---
title: "CachePolicy"
description: "Supported prompt-cache mechanisms; omitted details are unknown."
source: "https://reference.langchain.com/python/langchain-core/language_models/model_profile/CachePolicy"
category: "reference"
tags: [reference, langchain-core, language_models, model_profile, cachepolicy]
---

# CachePolicy

> **Class** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/language_models/model_profile/CachePolicy)

Supported prompt-cache mechanisms; omitted details are unknown.

## Signature

```python
CachePolicy()
```

## Extends

- `TypedDict`

## Constructors

```python
__init__(
    implicit: bool | ImplicitCachePolicy,
    explicit: bool | ExplicitCachePolicy,
)
```

| Name | Type |
|------|------|
| `implicit` | `bool \| ImplicitCachePolicy` |
| `explicit` | `bool \| ExplicitCachePolicy` |

## Properties

- `implicit`
- `explicit`

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/4ff349f6f030ec4b6aefb0813f65077980d0b283/libs/core/langchain_core/language_models/model_profile.py#L35)
