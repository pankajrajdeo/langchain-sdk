---
title: "exceptions_to_handle"
description: "The exceptions on which fallbacks should be tried."
source: "https://reference.langchain.com/python/langchain-core/runnables/fallbacks/RunnableWithFallbacks/exceptions_to_handle"
category: "reference"
tags: [reference, langchain-core, runnables, fallbacks, runnablewithfallbacks, exceptions_to_handle]
---

# exceptions_to_handle

> **Attribute** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/runnables/fallbacks/RunnableWithFallbacks/exceptions_to_handle)

The exceptions on which fallbacks should be tried.

Any exception that is not a subclass of these exceptions will be raised immediately.

## Signature

```python
exceptions_to_handle: tuple[type[BaseException], ...] = (Exception,)
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/7f785342578c8a3b0353fdf2fa25438c57c8f84c/libs/core/langchain_core/runnables/fallbacks.py#L92)
