---
title: "delta_channels_to_snapshot"
description: "Return the set of DeltaChannel names that should snapshot now."
source: "https://reference.langchain.com/python/langgraph/pregel/_checkpoint/delta_channels_to_snapshot"
category: "reference"
tags: [reference, langgraph, pregel, checkpoint, delta_channels_to_snapshot]
---

# delta_channels_to_snapshot

> **Function** in `langgraph`

📖 [View in docs](https://reference.langchain.com/python/langgraph/pregel/_checkpoint/delta_channels_to_snapshot)

Return the set of DeltaChannel names that should snapshot now.

A channel snapshots when EITHER its accumulated update count reaches
`snapshot_frequency` OR the total supersteps since its last snapshot
reaches `DELTA_MAX_SUPERSTEPS_SINCE_SNAPSHOT`. A channel without a version
was never written on this branch, so it has nothing to snapshot. This is a
pure predicate — no mutation.

## Signature

```python
delta_channels_to_snapshot(
    channels: Mapping[str, BaseChannel],
    counters_since_delta_snapshot: Mapping[str, tuple[int, int]],
    channel_versions: ChannelVersions,
) -> set[str]
```

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/7c7d5cb3ea9da0a83685cc9be6e73799470afe1c/libs/langgraph/langgraph/pregel/_checkpoint.py#L110)
