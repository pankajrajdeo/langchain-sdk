---
title: "pydantic_to_dict"
description: "Convert any Pydantic model to dict, compatible with both v1 and v2."
source: "https://reference.langchain.com/python/langchain-core/document_loaders/langsmith/pydantic_to_dict"
category: "reference"
tags: [reference, langchain-core, document_loaders, langsmith, pydantic_to_dict]
---

# pydantic_to_dict

> **Function** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/tracers/_compat/pydantic_to_dict)

Convert any Pydantic model to dict, compatible with both v1 and v2.

## Signature

```python
pydantic_to_dict(
    obj: Any,
    kwargs: Any = {},
) -> dict[str, Any]
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `obj` | `Any` | Yes | The Pydantic model to convert. |
| `**kwargs` | `Any` | No | Additional arguments passed to `model_dump`/`dict`. (default: `{}`) |

## Returns

`dict[str, Any]`

Dictionary representation of the model.

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/7f785342578c8a3b0353fdf2fa25438c57c8f84c/libs/core/langchain_core/tracers/_compat.py#L68)
