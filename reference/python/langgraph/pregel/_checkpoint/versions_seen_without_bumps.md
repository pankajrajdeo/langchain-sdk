---
title: "versions_seen_without_bumps"
description: "versions_seen as the nodes read it: an entry a bump advanced goes back to the version the node really read, or away if it never read one."
source: "https://reference.langchain.com/python/langgraph/pregel/_checkpoint/versions_seen_without_bumps"
category: "reference"
tags: [reference, langgraph, pregel, checkpoint, versions_seen_without_bumps]
---

# versions_seen_without_bumps

> **Function** in `langgraph`

📖 [View in docs](https://reference.langchain.com/python/langgraph/pregel/_checkpoint/versions_seen_without_bumps)

`versions_seen` as the nodes read it: an entry a bump advanced goes back
to the version the node really read, or away if it never read one.

## Signature

```python
versions_seen_without_bumps(
    versions_seen: dict[str, ChannelVersions],
) -> dict[str, ChannelVersions]
```

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/288f4046d72b2af31b1c5a9b3b8f5ce6a97ed0db/libs/langgraph/langgraph/pregel/_checkpoint.py#L414)
