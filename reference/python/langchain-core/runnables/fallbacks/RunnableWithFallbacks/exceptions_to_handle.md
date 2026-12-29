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

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/a561b67a812d4c5d4fb6fc2a108e7da8d6a1c68e/libs/core/langchain_core/runnables/fallbacks.py#L92)
