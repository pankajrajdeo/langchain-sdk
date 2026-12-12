---
title: "AsyncBackgroundExecutor"
description: "A context manager that runs async tasks in the background. Uses the current event loop to delegate tasks to asyncio tasks. On exit, - cancels any tasks with __cancel_on_exit__=True - waits for all..."
source: "https://reference.langchain.com/python/langgraph/pregel/_executor/AsyncBackgroundExecutor"
category: "reference"
tags: [reference, langgraph, pregel, executor, asyncbackgroundexecutor]
---

# AsyncBackgroundExecutor

> **Class** in `langgraph`

📖 [View in docs](https://reference.langchain.com/python/langgraph/pregel/_executor/AsyncBackgroundExecutor)

A context manager that runs async tasks in the background.
Uses the current event loop to delegate tasks to asyncio tasks.
On exit,
- cancels any tasks with `__cancel_on_exit__=True`
- waits for all tasks to finish
- re-raises the first exception from tasks with `__reraise_on_exit__=True`
  ignoring CancelledError

## Signature

```python
AsyncBackgroundExecutor(
    self,
    config: RunnableConfig,
)
```

## Extends

- `AbstractAsyncContextManager`

## Constructors

```python
__init__(
    self,
    config: RunnableConfig,
) -> None
```

| Name | Type |
|------|------|
| `config` | `RunnableConfig` |

## Properties

- `tasks`
- `sentinel`
- `loop`
- `semaphore`

## Methods

- [`submit()`](https://reference.langchain.com/python/langgraph/pregel/_executor/AsyncBackgroundExecutor/submit)
- [`done()`](https://reference.langchain.com/python/langgraph/pregel/_executor/AsyncBackgroundExecutor/done)

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/288f4046d72b2af31b1c5a9b3b8f5ce6a97ed0db/libs/langgraph/langgraph/pregel/_executor.py#L130)
