---
title: "ensure_message_ids"
description: "Give the messages written to messages channels stable ids."
source: "https://reference.langchain.com/python/langgraph/pregel/_messages/ensure_message_ids"
category: "reference"
tags: [reference, langgraph, pregel, messages, ensure_message_ids]
---

# ensure_message_ids

> **Function** in `langgraph`

📖 [View in docs](https://reference.langchain.com/python/langgraph/pregel/_messages/ensure_message_ids)

Give the messages written to messages channels stable ids.

A message saved without an id gets one later, when a reducer reads it, so
the `updates` stream, the saved write and the state can each show a
different id, and a replay or fork from that checkpoint mints a new one.
A `DeltaChannel` replays its saved writes on every read, so there the id
can change on every read.

A `StateGraph` input is one write to `START`; the values in it get ids by
the channel they go to, so the input checkpoint saves them. In a graph
with one root channel, the whole input goes to that channel.

A write that changes is replaced in `writes`: lists and dicts the caller
passed in are never changed, only the ids of message objects.

## Signature

```python
ensure_message_ids(
    channels: Mapping[str, object],
    writes: Sequence[tuple[str, object]],
) -> None
```

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/c8a9bdda08070810f3f138f7d8f86236adc9a3bd/libs/langgraph/langgraph/pregel/_messages.py#L534)
