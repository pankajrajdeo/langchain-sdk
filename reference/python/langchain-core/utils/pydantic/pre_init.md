---
title: "pre_init"
description: "Decorator to run a function before model initialization."
source: "https://reference.langchain.com/python/langchain-core/utils/pydantic/pre_init"
category: "reference"
tags: [reference, langchain-core, utils, pydantic, pre_init]
---

# pre_init

> **Function** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/utils/pydantic/pre_init)

Decorator to run a function before model initialization.

## Signature

```python
pre_init(
    func: Callable[[Any, dict[str, Any]], Any],
) -> Callable[[Any, dict[str, Any]], Any]
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `func` | `Callable[[Any, dict[str, Any]], Any]` | Yes | The function to run before model initialization. |

## Returns

`Callable[[Any, dict[str, Any]], Any]`

The decorated function.

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/a561b67a812d4c5d4fb6fc2a108e7da8d6a1c68e/libs/core/langchain_core/utils/pydantic.py#L130)
