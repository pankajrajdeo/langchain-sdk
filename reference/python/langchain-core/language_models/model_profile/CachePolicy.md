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

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/f0045dbc252b419886ff706a934c87638a65538a/libs/core/langchain_core/language_models/model_profile.py#L35)
