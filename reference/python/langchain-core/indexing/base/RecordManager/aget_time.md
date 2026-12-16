---
title: "aget_time"
description: "Asynchronously get the current server time as a high resolution timestamp."
source: "https://reference.langchain.com/python/langchain-core/indexing/base/RecordManager/aget_time"
category: "reference"
tags: [reference, langchain-core, indexing, base, recordmanager, aget_time]
---

# aget_time

> **Method** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/indexing/base/RecordManager/aget_time)

Asynchronously get the current server time as a high resolution timestamp.

It's important to get this from the server to ensure a monotonic clock,
otherwise there may be data loss when cleaning up old documents!

## Signature

```python
aget_time(
    self,
) -> float
```

## Returns

`float`

The current server time as a float timestamp.

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/7f785342578c8a3b0353fdf2fa25438c57c8f84c/libs/core/langchain_core/indexing/base.py#L87)
