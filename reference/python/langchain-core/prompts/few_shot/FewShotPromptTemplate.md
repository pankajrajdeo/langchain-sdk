---
title: "FewShotPromptTemplate"
description: "Prompt template that contains few shot examples."
source: "https://reference.langchain.com/python/langchain-core/prompts/few_shot/FewShotPromptTemplate"
category: "reference"
tags: [reference, langchain-core, prompts, few_shot, fewshotprompttemplate]
---

# FewShotPromptTemplate

> **Class** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/prompts/few_shot/FewShotPromptTemplate)

Prompt template that contains few shot examples.

## Signature

```python
FewShotPromptTemplate(
    self,
    kwargs: Any = {},
)
```

## Extends

- `_FewShotPromptTemplateMixin`
- `StringPromptTemplate`

## Constructors

```python
__init__(
    self,
    kwargs: Any = {},
) -> None
```

| Name | Type |
|------|------|
| `kwargs` | `Any` |

## Properties

- `validate_template`
- `example_prompt`
- `suffix`
- `example_separator`
- `prefix`
- `template_format`
- `model_config`

## Methods

- [`is_lc_serializable()`](https://reference.langchain.com/python/langchain-core/prompts/few_shot/FewShotPromptTemplate/is_lc_serializable)
- [`template_is_valid()`](https://reference.langchain.com/python/langchain-core/prompts/few_shot/FewShotPromptTemplate/template_is_valid)
- [`format()`](https://reference.langchain.com/python/langchain-core/prompts/few_shot/FewShotPromptTemplate/format)
- [`aformat()`](https://reference.langchain.com/python/langchain-core/prompts/few_shot/FewShotPromptTemplate/aformat)
- [`save()`](https://reference.langchain.com/python/langchain-core/prompts/few_shot/FewShotPromptTemplate/save)

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/7f785342578c8a3b0353fdf2fa25438c57c8f84c/libs/core/langchain_core/prompts/few_shot.py#L120)
