---
title: "coro_with_context"
description: "Schedule a coroutine in a context; create_task has no effect."
source: "https://reference.langchain.com/python/langchain-core/runnables/utils/coro_with_context"
category: "reference"
tags: [reference, langchain-core, runnables, utils, coro_with_context]
---

# coro_with_context

> **Function** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/runnables/utils/coro_with_context)

Schedule a coroutine in a context; `create_task` has no effect.

## Signature

```python
coro_with_context(
    coro: Awaitable[_T],
    context: Context,
    *,
    create_task: bool = False,
) -> Awaitable[_T]
```

## ⚠️ Deprecated

Deprecated since version 1.9.0. Use asyncio.create_task instead. Will be removed in version 2.0.0.

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/4ff349f6f030ec4b6aefb0813f65077980d0b283/libs/core/langchain_core/runnables/utils.py#L144)
