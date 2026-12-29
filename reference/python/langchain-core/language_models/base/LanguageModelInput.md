---
title: "LanguageModelInput"
description: "Type Alias in langchain_core"
source: "https://reference.langchain.com/python/langchain-core/language_models/base/LanguageModelInput"
category: "reference"
tags: [reference, langchain-core, language_models, base, languagemodelinput]
---

# LanguageModelInput

> **Type Alias** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/language_models/base/LanguageModelInput)

Input to a language model.

A single `BaseMessage` is treated as a one-message conversation.

## Signature

```python
LanguageModelInput = PromptValue | str | BaseMessage | Sequence[MessageLikeRepresentation]
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/a561b67a812d4c5d4fb6fc2a108e7da8d6a1c68e/libs/core/langchain_core/language_models/base.py#L140)
