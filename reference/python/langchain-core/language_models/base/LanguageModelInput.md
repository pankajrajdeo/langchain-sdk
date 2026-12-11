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

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/4ff349f6f030ec4b6aefb0813f65077980d0b283/libs/core/langchain_core/language_models/base.py#L140)
