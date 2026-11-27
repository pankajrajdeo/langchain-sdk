---
title: "aformat_prompt"
description: "Async create PromptValue."
source: "https://reference.langchain.com/python/langchain-core/prompts/base/BasePromptTemplate/aformat_prompt"
category: "reference"
tags: [reference, langchain-core, prompts, base, baseprompttemplate, aformat_prompt]
---

# aformat_prompt

> **Method** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/prompts/base/BasePromptTemplate/aformat_prompt)

Async create `PromptValue`.

## Signature

```python
aformat_prompt(
    self,
    kwargs: Any = {},
) -> PromptValue
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `**kwargs` | `Any` | No | Any arguments to be passed to the prompt template. (default: `{}`) |

## Returns

`PromptValue`

The output of the prompt.

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/a2d98c255a705e577019bd7b747c5073747e25b5/libs/core/langchain_core/prompts/base.py#L278)
