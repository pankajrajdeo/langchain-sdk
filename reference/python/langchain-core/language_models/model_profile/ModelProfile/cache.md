---
title: "cache"
description: "Provider-advertised prompt-cache policy from models.dev v2."
source: "https://reference.langchain.com/python/langchain-core/language_models/model_profile/ModelProfile/cache"
category: "reference"
tags: [reference, langchain-core, language_models, model_profile, modelprofile, cache]
---

# cache

> **Attribute** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/language_models/model_profile/ModelProfile/cache)

Provider-advertised prompt-cache policy from models.dev v2.

Absent means unknown; `False` means unsupported. An object describes
implicit and/or explicit caching, with `True` meaning supported without
further details and `False` meaning that mechanism is unsupported. Nested
keys and target names are open-ended to tolerate upstream additions.
Duration strings use `ms`, `s`, `m`, `h`, or `d` units.

These are supported options, not the effective request configuration or
live cache state. They do not guarantee a cache hit or specify whether
retention is a minimum or maximum; account for provider semantics and the
actual request settings before estimating expiry.

## Signature

```python
cache: Literal[False] | CachePolicy
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/5069bb328ccc4fbb853ebd8c53556301f1274cf0/libs/core/langchain_core/language_models/model_profile.py#L204)
