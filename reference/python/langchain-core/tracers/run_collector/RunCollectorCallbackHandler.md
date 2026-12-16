---
title: "RunCollectorCallbackHandler"
description: "Tracer that collects all nested runs in a list."
source: "https://reference.langchain.com/python/langchain-core/tracers/run_collector/RunCollectorCallbackHandler"
category: "reference"
tags: [reference, langchain-core, tracers, run_collector, runcollectorcallbackhandler]
---

# RunCollectorCallbackHandler

> **Class** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/tracers/run_collector/RunCollectorCallbackHandler)

Tracer that collects all nested runs in a list.

This tracer is useful for inspection and evaluation purposes.

## Signature

```python
RunCollectorCallbackHandler(
    self,
    example_id: UUID | str | None = None,
    kwargs: Any = {},
)
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `example_id` | `UUID \| str \| None` | No | The ID of the example being traced. (default: `None`) |
| `**kwargs` | `Any` | No | Additional keyword arguments. (default: `{}`) |

## Extends

- `BaseTracer`

## Constructors

```python
__init__(
    self,
    example_id: UUID | str | None = None,
    kwargs: Any = {},
) -> None
```

| Name | Type |
|------|------|
| `example_id` | `UUID \| str \| None` |
| `kwargs` | `Any` |

## Properties

- `name`
- `example_id`
- `traced_runs`

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/7f785342578c8a3b0353fdf2fa25438c57c8f84c/libs/core/langchain_core/tracers/run_collector.py#L11)
