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

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/5069bb328ccc4fbb853ebd8c53556301f1274cf0/libs/core/langchain_core/language_models/model_profile.py#L35)
