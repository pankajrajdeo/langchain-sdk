---
title: "model_validate"
description: "Validate obj against a Pydantic model class of either major version."
source: "https://reference.langchain.com/python/langchain-core/utils/pydantic/model_validate"
category: "reference"
tags: [reference, langchain-core, utils, pydantic, model_validate]
---

# model_validate

> **Function** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/utils/pydantic/model_validate)

Validate `obj` against a Pydantic model class of either major version.

Dispatches to the correct method for Pydantic v1 (`parse_obj`) or v2
(`model_validate`), so callers holding a `TypeBaseModel` don't have to
branch on the model's version themselves.

## Signature

```python
model_validate(
    model: TypeBaseModel,
    obj: Any,
) -> PydanticBaseModel
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `model` | `TypeBaseModel` | Yes | The Pydantic model class to validate against. |
| `obj` | `Any` | Yes | The object to validate. |

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/7f785342578c8a3b0353fdf2fa25438c57c8f84c/libs/core/langchain_core/utils/pydantic.py#L372)
