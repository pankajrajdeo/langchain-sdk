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

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/2d0dc8c66c5b11e74e58dbe7fa01a09b28158d26/libs/langgraph/langgraph/pregel/_checkpoint.py#L505)
