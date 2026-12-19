---
title: "from_checkpoint"
description: "Restore from MISSING, a plain list, a DeltaChannel snapshot, or the _Transcript the saver's get_transcript returned for the checkpoint's pointer."
source: "https://reference.langchain.com/python/langgraph/channels/transcript/TranscriptChannel/from_checkpoint"
category: "reference"
tags: [reference, langgraph, channels, transcript, transcriptchannel, from_checkpoint]
---

# from_checkpoint

> **Method** in `langgraph`

📖 [View in docs](https://reference.langchain.com/python/langgraph/channels/transcript/TranscriptChannel/from_checkpoint)

Restore from `MISSING`, a plain list, a `DeltaChannel` snapshot, or the
`_Transcript` the saver's `get_transcript` returned for the checkpoint's
pointer.

## Signature

```python
from_checkpoint(
    self,
    checkpoint: Any,
) -> Self
```

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/452cf7cd7941c826eac700af27374650198dca13/libs/langgraph/langgraph/channels/transcript.py#L154)
