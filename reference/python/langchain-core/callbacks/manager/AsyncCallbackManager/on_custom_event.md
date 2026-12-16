---
title: "on_custom_event"
description: "Dispatch an adhoc event to the handlers (async version)."
source: "https://reference.langchain.com/python/langchain-core/callbacks/manager/AsyncCallbackManager/on_custom_event"
category: "reference"
tags: [reference, langchain-core, callbacks, manager, asynccallbackmanager, on_custom_event]
---

# on_custom_event

> **Method** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/callbacks/manager/AsyncCallbackManager/on_custom_event)

Dispatch an adhoc event to the handlers (async version).

This event should NOT be used in any internal LangChain code. The event is meant
specifically for users of the library to dispatch custom events that are
tailored to their application.

## Signature

```python
on_custom_event(
    self,
    name: str,
    data: Any,
    run_id: UUID | None = None,
    kwargs: Any = {},
) -> None
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `name` | `str` | Yes | The name of the adhoc event. |
| `data` | `Any` | Yes | The data for the adhoc event. |
| `run_id` | `UUID \| None` | No | The ID of the run. (default: `None`) |

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/7f785342578c8a3b0353fdf2fa25438c57c8f84c/libs/core/langchain_core/callbacks/manager.py#L2106)
