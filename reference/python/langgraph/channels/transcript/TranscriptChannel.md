---
title: "TranscriptChannel"
description: "Message list stored as an append-only transcript."
source: "https://reference.langchain.com/python/langgraph/channels/transcript/TranscriptChannel"
category: "reference"
tags: [reference, langgraph, channels, transcript, transcriptchannel]
---

# TranscriptChannel

> **Class** in `langgraph`

📖 [View in docs](https://reference.langchain.com/python/langgraph/channels/transcript/TranscriptChannel)

Message list stored as an append-only transcript.

!!! warning "Beta"

    `TranscriptChannel` is in beta and its API may change in future
    releases. It needs a checkpointer that implements `get_transcript`.

Nodes see the same list as with `add_messages`: updates go through the
`add_messages` reducer, and `Overwrite` replaces the list. The checkpoint
keeps only a pointer `(transcript_id, head)`, and each message is written
once, as one entry of the transcript:

    _TranscriptEntry(seq, message_id, value, search_text)

- `seq` is the message's 1-based position in the list, so entries `1..head`
  are the list at that checkpoint.
- `message_id` is the message's `id`. `add_messages` gives an id to a message
  written without one. A message that reaches the list without a non-empty
  string id, which only `Overwrite` allows, raises `InvalidUpdateError`.
- `value` is the message as it was last written or loaded.
- `search_text` is `search_text(value)`: by default a human or AI message's
  text, else `None`. Pass a function to choose what thread search matches,
  such as only the messages a user sees, or `None` to search nothing.

Entries up to the head of the checkpoint the channel was loaded from, or last
handed to `put` (see `after_put`), are stored. After each update the channel
compares the new list with its entries by position, and at the first
difference, index `k`:

- No difference: nothing new is stored, but the write still makes a new
  version, as with `add_messages`.
- `k` at or past the stored head: nothing stored changes, so the next
  checkpoint appends the entries past the stored head to the same
  transcript. Appends, and edits of messages added since the last save,
  land here.
- `k` below the stored head: a new transcript forks off the stored one,
  sharing its first `k` entries, and the rest of the list is copied into it
  with the same `message_id`s. An edit, a `RemoveMessage`,
  `REMOVE_ALL_MESSAGES` or an `Overwrite` that changes stored messages forks.
- The stored head has later entries (`has_later_entries`): an append forks
  too, at the stored head.

Only writes reach the transcript. A list or message changed in place must be
written back, as itself or as a copy. The channel keeps a deep copy of each
message as it was last written or loaded, and a message written back counts
as changed when it differs from that copy, including inside a field's value
such as `tool_calls`, or when comparing them fails, as with a NumPy array in
a field. Entries hold the copies, so a change made in place before a
background `put` serializes them does not reach the transcript.

A thread whose checkpoint holds a plain list, or a `DeltaChannel` snapshot,
keeps behaving like `add_messages` for its whole life and never writes a
transcript.

Runs that overlap on one thread each keep their own messages. When two runs
load the same messages and both append to them, the run whose save comes
second moves its appends to a new transcript forked off the shared one, as
an edit does, and goes on. Both runs finish, the thread's latest checkpoint
is the last one either run made, and the other run's messages stay in the
history, as with `add_messages`. `update_state` and `bulk_update_state` fork
the same way when their save comes second.

## Signature

```python
TranscriptChannel(
    self,
    typ: Any,
    *,
    search_text: Callable[[Any], str | None] | None = _message_text,
)
```

## Extends

- `BaseChannel[list, Any, Any]`

## Constructors

```python
__init__(
    self,
    typ: Any,
    *,
    search_text: Callable[[Any], str | None] | None = _message_text,
) -> None
```

| Name | Type |
|------|------|
| `typ` | `Any` |
| `search_text` | `Callable[[Any], str \| None] \| None` |

## Properties

- `ValueType`
- `UpdateType`

## Methods

- [`copy()`](https://reference.langchain.com/python/langgraph/channels/transcript/TranscriptChannel/copy)
- [`from_checkpoint()`](https://reference.langchain.com/python/langgraph/channels/transcript/TranscriptChannel/from_checkpoint)
- [`update()`](https://reference.langchain.com/python/langgraph/channels/transcript/TranscriptChannel/update)
- [`get()`](https://reference.langchain.com/python/langgraph/channels/transcript/TranscriptChannel/get)
- [`is_available()`](https://reference.langchain.com/python/langgraph/channels/transcript/TranscriptChannel/is_available)
- [`checkpoint()`](https://reference.langchain.com/python/langgraph/channels/transcript/TranscriptChannel/checkpoint)
- [`after_put()`](https://reference.langchain.com/python/langgraph/channels/transcript/TranscriptChannel/after_put)

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/2d0dc8c66c5b11e74e58dbe7fa01a09b28158d26/libs/langgraph/langgraph/channels/transcript.py#L41)
