---
title: "optional_variables"
description: "A list of the names of the variables for placeholder or MessagePlaceholder that are optional."
source: "https://reference.langchain.com/python/langchain-core/prompts/base/BasePromptTemplate/optional_variables"
category: "reference"
tags: [reference, langchain-core, prompts, base, baseprompttemplate, optional_variables]
---

# optional_variables

> **Attribute** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/prompts/base/BasePromptTemplate/optional_variables)

A list of the names of the variables for placeholder or `MessagePlaceholder` that
are optional.

These variables are auto inferred from the prompt and user need not provide them.

## Signature

```python
optional_variables: list[str] = Field(default=[])
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/4ff349f6f030ec4b6aefb0813f65077980d0b283/libs/core/langchain_core/prompts/base.py#L48)
