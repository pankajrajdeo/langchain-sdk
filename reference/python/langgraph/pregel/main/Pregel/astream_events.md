---
title: "astream_events"
description: "Async variant of stream_events."
source: "https://reference.langchain.com/python/langgraph/pregel/main/Pregel/astream_events"
category: "reference"
tags: [reference, langgraph, pregel, main, astream_events]
---

# astream_events

> **Method** in `langgraph`

📖 [View in docs](https://reference.langchain.com/python/langgraph/pregel/main/Pregel/astream_events)

Async variant of `stream_events`.

For `version="v3"`, returns an `AsyncGraphRunStream` whose
projections can be awaited concurrently; each subscribed cursor
drives the pump when its buffer is empty. The same nesting
limitation as the sync path applies — see `stream_events` for
details.

!!! warning "Deprecated v3 streaming API"

    `version="v3"` is deprecated and will be removed in LangGraph
    1.4.0. Use `astream()` with `stream_mode` and `version="v2"`
    instead. See the
    [migration guide](../../../../../../migrate/event-streaming.md).

See `stream_events` for full argument and return documentation.

## Signature

```python
astream_events(
    self,
    input: InputT | Command | None,
    config: RunnableConfig | None = None,
    *,
    version: Literal['v1', 'v2', 'v3'] = 'v2',
    transformers: Sequence[Callable[[tuple[str, ...]], Any]] | None = None,
    kwargs: Any = {},
) -> AsyncIterator[StreamEvent] | Awaitable[Any]
```

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/288f4046d72b2af31b1c5a9b3b8f5ce6a97ed0db/libs/langgraph/langgraph/pregel/main.py#L3866)
