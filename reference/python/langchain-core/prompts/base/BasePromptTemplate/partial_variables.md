---
title: "partial_variables"
description: "A dictionary of the partial variables the prompt template carries."
source: "https://reference.langchain.com/python/langchain-core/prompts/base/BasePromptTemplate/partial_variables"
category: "reference"
tags: [reference, langchain-core, prompts, base, baseprompttemplate, partial_variables]
---

# partial_variables

> **Attribute** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/prompts/base/BasePromptTemplate/partial_variables)

A dictionary of the partial variables the prompt template carries.

Partial variables populate the template so that you don't need to pass them in every
time you call the prompt.

## Signature

```python
partial_variables: Mapping[str, Any] = Field(default_factory=dict)
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/7f785342578c8a3b0353fdf2fa25438c57c8f84c/libs/core/langchain_core/prompts/base.py#L67)
