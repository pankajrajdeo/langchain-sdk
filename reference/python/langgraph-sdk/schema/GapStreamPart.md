---
title: "GapStreamPart"
description: "Control event saying the stream may be missing events."
source: "https://reference.langchain.com/python/langgraph-sdk/schema/GapStreamPart"
category: "reference"
tags: [reference, langgraph-sdk, schema, gapstreampart]
---

# GapStreamPart

> **Class** in `langgraph_sdk`

📖 [View in docs](https://reference.langchain.com/python/langgraph-sdk/schema/GapStreamPart)

Control event saying the stream may be missing events.

The server sends it first when a stream rejoins a run whose earlier events
may no longer be kept, and can send it mid-stream. A `"too_large"` gap
stands in for the one event it replaced.

On a gap, re-read the thread state once (e.g. `client.threads.get_state`)
and keep reading the stream; it carries on with the events that follow.
In `"v1"` streams it arrives as a `StreamPart` whose `event` is `"gap"`.

## Signature

```python
GapStreamPart()
```

## Extends

- `TypedDict`

## Constructors

```python
__init__(
    type: Literal['gap'],
    ns: list[str],
    data: GapPayload,
)
```

| Name | Type |
|------|------|
| `type` | `Literal['gap']` |
| `ns` | `list[str]` |
| `data` | `GapPayload` |

## Properties

- `type`
- `ns`
- `data`

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/ccf8409396af28493c2bfb15a79406dabb408c31/libs/sdk-py/langgraph_sdk/schema.py#L890)
