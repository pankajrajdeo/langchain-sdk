---
title: "after_put"
description: "Record that the checkpoint holding ref was handed to the saver's put."
source: "https://reference.langchain.com/python/langgraph/channels/transcript/TranscriptChannel/after_put"
category: "reference"
tags: [reference, langgraph, channels, transcript, transcriptchannel, after_put]
---

# after_put

> **Method** in `langgraph`

📖 [View in docs](https://reference.langchain.com/python/langgraph/channels/transcript/TranscriptChannel/after_put)

Record that the checkpoint holding `ref` was handed to the saver's `put`.

Entries up to `ref.head` then count as stored: later checkpoints carry
only the entries added after them, and a change to a stored entry forks.
Call it before the next `update`, without waiting for `put` to return;
the next checkpoint's parent is this one either way.

## Signature

```python
after_put(
    self,
    ref: _TranscriptRef,
) -> None
```

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/7e673f6171dc7550f0b357f24ac5dcb645ed4c62/libs/langgraph/langgraph/channels/transcript.py#L254)
