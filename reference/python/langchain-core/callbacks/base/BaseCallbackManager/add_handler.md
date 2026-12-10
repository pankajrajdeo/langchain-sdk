---
title: "add_handler"
description: "Add a handler to the callback manager."
source: "https://reference.langchain.com/python/langchain-core/callbacks/base/BaseCallbackManager/add_handler"
category: "reference"
tags: [reference, langchain-core, callbacks, base, basecallbackmanager, add_handler]
---

# add_handler

> **Method** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/callbacks/base/BaseCallbackManager/add_handler)

Add a handler to the callback manager.

## Signature

```python
add_handler(
    self,
    handler: BaseCallbackHandler,
    inherit: bool = True,
) -> None
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `handler` | `BaseCallbackHandler` | Yes | The handler to add. |
| `inherit` | `bool` | No | Whether to inherit the handler. (default: `True`) |

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/d614981748c4dbdbb4e23eba123f276910fdfc6b/libs/core/langchain_core/callbacks/base.py#L1111)
