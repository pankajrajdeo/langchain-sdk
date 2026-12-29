---
title: "custom_get_token_ids"
description: "Optional encoder to use for counting tokens."
source: "https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/custom_get_token_ids"
category: "reference"
tags: [reference, langchain-core, language_models, base, baselanguagemodel, custom_get_token_ids]
---

# custom_get_token_ids

> **Attribute** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/language_models/base/BaseLanguageModel/custom_get_token_ids)

Optional encoder to use for counting tokens.

## Signature

```python
custom_get_token_ids: Callable[[str], list[int]] | None = Field(default=None, exclude=True)
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/a561b67a812d4c5d4fb6fc2a108e7da8d6a1c68e/libs/core/langchain_core/language_models/base.py#L218)
