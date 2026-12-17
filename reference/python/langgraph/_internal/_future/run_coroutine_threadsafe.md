---
title: "run_coroutine_threadsafe"
description: "Submit a coroutine object to a given event loop."
source: "https://reference.langchain.com/python/langgraph/_internal/_future/run_coroutine_threadsafe"
category: "reference"
tags: [reference, langgraph, internal, future, run_coroutine_threadsafe]
---

# run_coroutine_threadsafe

> **Function** in `langgraph`

📖 [View in docs](https://reference.langchain.com/python/langgraph/_internal/_future/run_coroutine_threadsafe)

Submit a coroutine object to a given event loop.

Return an asyncio.Future to access the result.

## Signature

```python
run_coroutine_threadsafe(
    coro: Coroutine[None, None, T],
    loop: asyncio.AbstractEventLoop,
    *,
    lazy: bool,
    name: str | None = None,
    context: contextvars.Context | None = None,
) -> asyncio.Future[T]
```

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/7e673f6171dc7550f0b357f24ac5dcb645ed4c62/libs/langgraph/langgraph/_internal/_future.py#L186)
