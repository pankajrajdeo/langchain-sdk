---
title: "is_pydantic_v2_subclass"
description: "Check if the given class is Pydantic v2-like."
source: "https://reference.langchain.com/python/langchain-core/utils/pydantic/is_pydantic_v2_subclass"
category: "reference"
tags: [reference, langchain-core, utils, pydantic, is_pydantic_v2_subclass]
---

# is_pydantic_v2_subclass

> **Function** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/utils/pydantic/is_pydantic_v2_subclass)

Check if the given class is Pydantic v2-like.

## Signature

```python
is_pydantic_v2_subclass(
    cls: type,
) -> TypeGuard[type[BaseModel]]
```

## Returns

`TypeGuard[type[BaseModel]]`

`True` if the given class is a subclass of Pydantic `BaseModel` 2.x.

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/7f785342578c8a3b0353fdf2fa25438c57c8f84c/libs/core/langchain_core/utils/pydantic.py#L88)
