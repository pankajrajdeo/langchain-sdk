---
title: "on_chain_start"
description: "Async run when chain starts running."
source: "https://reference.langchain.com/python/langchain-core/callbacks/manager/AsyncCallbackManager/on_chain_start"
category: "reference"
tags: [reference, langchain-core, callbacks, manager, asynccallbackmanager, on_chain_start]
---

# on_chain_start

> **Method** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/callbacks/manager/AsyncCallbackManager/on_chain_start)

Async run when chain starts running.

## Signature

```python
on_chain_start(
    self,
    serialized: dict[str, Any] | None,
    inputs: dict[str, Any] | Any,
    run_id: UUID | None = None,
    kwargs: Any = {},
) -> AsyncCallbackManagerForChainRun
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `serialized` | `dict[str, Any] \| None` | Yes | The serialized chain. |
| `inputs` | `dict[str, Any] \| Any` | Yes | The inputs to the chain. |
| `run_id` | `UUID \| None` | No | The ID of the run. (default: `None`) |
| `**kwargs` | `Any` | No | Additional keyword arguments. (default: `{}`) |

## Returns

`AsyncCallbackManagerForChainRun`

The async callback manager for the chain run.

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/7f785342578c8a3b0353fdf2fa25438c57c8f84c/libs/core/langchain_core/callbacks/manager.py#L2013)
