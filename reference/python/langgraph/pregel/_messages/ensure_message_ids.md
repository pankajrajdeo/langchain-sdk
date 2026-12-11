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

`input_run_id` marks `writes` as the input of that run. A message in them
without an id, or with an empty one, gets `input_message_id`; others get a
random id. A run id that is not a UUID gives random ids too, and so does
an id already used by a message in `saved`, the thread's channels.

A write that changes is replaced in `writes`: lists and dicts the caller
passed in are never changed, only the ids of message objects.

## Signature

```python
ensure_message_ids(
    channels: Mapping[str, object],
    writes: Sequence[tuple[str, object]],
    *,
    input_run_id: str | UUID | None = None,
    saved: Mapping[str, BaseChannel] | None = None,
) -> None
```

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/7c7d5cb3ea9da0a83685cc9be6e73799470afe1c/libs/langgraph/langgraph/pregel/_messages.py#L896)
