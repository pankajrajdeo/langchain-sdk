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

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/d614981748c4dbdbb4e23eba123f276910fdfc6b/libs/core/langchain_core/language_models/base.py#L140)
