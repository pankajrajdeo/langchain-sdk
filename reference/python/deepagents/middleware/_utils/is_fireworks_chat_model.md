---
title: "is_fireworks_chat_model"
description: "Return whether model is a langchain_fireworks chat model."
source: "https://reference.langchain.com/python/deepagents/middleware/_utils/is_fireworks_chat_model"
category: "reference"
tags: [reference, deepagents, middleware, utils, is_fireworks_chat_model]
---

# is_fireworks_chat_model

> **Function** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/middleware/_utils/is_fireworks_chat_model)

Return whether `model` is a `langchain_fireworks` chat model.

Reads `sys.modules` rather than importing `langchain_fireworks`: an instance
of `ChatFireworks` implies its module is loaded.

## Signature

```python
is_fireworks_chat_model(
    model: object,
) -> bool
```

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/e01fa8682445afd1c7a383612f45fb20a25c6f33/libs/deepagents/deepagents/middleware/_utils.py#L77)
