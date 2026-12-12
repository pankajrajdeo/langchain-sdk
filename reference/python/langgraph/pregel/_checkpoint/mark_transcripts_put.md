---
title: "mark_transcripts_put"
description: "Tell the channels that wrote a transcript into checkpoint that it was handed to the saver's put."
source: "https://reference.langchain.com/python/langgraph/pregel/_checkpoint/mark_transcripts_put"
category: "reference"
tags: [reference, langgraph, pregel, checkpoint, mark_transcripts_put]
---

# mark_transcripts_put

> **Function** in `langgraph`

📖 [View in docs](https://reference.langchain.com/python/langgraph/pregel/_checkpoint/mark_transcripts_put)

Tell the channels that wrote a transcript into `checkpoint` that it was
handed to the saver's `put`.

Call it before the channels change again, without waiting for `put` to
return: the next checkpoint's parent is this one either way.

## Signature

```python
mark_transcripts_put(
    channels: Mapping[str, BaseChannel],
    checkpoint: Checkpoint,
) -> None
```

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/288f4046d72b2af31b1c5a9b3b8f5ce6a97ed0db/libs/langgraph/langgraph/pregel/_checkpoint.py#L493)
