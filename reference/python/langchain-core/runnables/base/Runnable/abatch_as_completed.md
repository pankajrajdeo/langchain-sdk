---
title: "abatch_as_completed"
description: "Run ainvoke in parallel on a list of inputs."
source: "https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/abatch_as_completed"
category: "reference"
tags: [reference, langchain-core, runnables, base, runnable, abatch_as_completed]
---

# abatch_as_completed

> **Method** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable/abatch_as_completed)

Run `ainvoke` in parallel on a list of inputs.

Yields results as they complete.

## Signature

```python
abatch_as_completed(
    self,
    inputs: Sequence[Input],
    config: RunnableConfig | Sequence[RunnableConfig] | None = None,
    *,
    return_exceptions: bool = False,
    kwargs: Any | None = {},
) -> AsyncIterator[tuple[int, Output | Exception]]
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `inputs` | `Sequence[Input]` | Yes | A list of inputs to the `Runnable`. |
| `config` | `RunnableConfig \| Sequence[RunnableConfig] \| None` | No | A config to use when invoking the `Runnable`.  The config supports standard keys like `'tags'`, `'metadata'` for tracing purposes, `'max_concurrency'` for controlling how much work to do in parallel, and other keys.  Please refer to `RunnableConfig` for more details. (default: `None`) |
| `return_exceptions` | `bool` | No | Whether to return exceptions instead of raising them. (default: `False`) |
| `**kwargs` | `Any \| None` | No | Additional keyword arguments to pass to the `Runnable`. (default: `{}`) |

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/7f785342578c8a3b0353fdf2fa25438c57c8f84c/libs/core/langchain_core/runnables/base.py#L1197)
