---
title: "TranscriptForks"
description: "Saves one chain of checkpoints, moving an append onto a fork of its transcript when another run appended there first."
source: "https://reference.langchain.com/python/langgraph/pregel/_checkpoint/TranscriptForks"
category: "reference"
tags: [reference, langgraph, pregel, checkpoint, transcriptforks]
---

# TranscriptForks

> **Class** in `langgraph`

📖 [View in docs](https://reference.langchain.com/python/langgraph/pregel/_checkpoint/TranscriptForks)

Saves one chain of checkpoints, moving an append onto a fork of its
transcript when another run appended there first.

Two runs that load the same messages of a transcript and both append to
them write the same seqs, so the saver rejects the second `put` with
`TranscriptConflictError`. That run's appends then go to a new fork of the
transcript, as an edit of a saved message does, and the run goes on with
its own messages, as it would with `add_messages`.

The channels never learn of the fork. Their later checkpoints still name the
old transcript, some made before the conflict was known, so each `put`
rewrites the writes of the checkpoint it is given, in place, to name the
fork.

## Signature

```python
TranscriptForks(
    self,
    parent: Checkpoint | None,
)
```

## Constructors

```python
__init__(
    self,
    parent: Checkpoint | None,
) -> None
```

| Name | Type |
|------|------|
| `parent` | `Checkpoint \| None` |

## Methods

- [`put()`](https://reference.langchain.com/python/langgraph/pregel/_checkpoint/TranscriptForks/put)
- [`aput()`](https://reference.langchain.com/python/langgraph/pregel/_checkpoint/TranscriptForks/aput)

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/452cf7cd7941c826eac700af27374650198dca13/libs/langgraph/langgraph/pregel/_checkpoint.py#L509)
