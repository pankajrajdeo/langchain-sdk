---
title: "max_count"
description: "View source on GitHub"
source: "https://reference.langchain.com/python/deepagents/middleware/filesystem/_CaseSensitiveGrepSchema/max_count"
category: "reference"
tags: [reference, deepagents, middleware, filesystem, casesensitivegrepschema, max_count]
---

# max_count

> **Attribute** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/middleware/filesystem/_CaseSensitiveGrepSchema/max_count)

## Signature

```python
max_count: int | None = Field(default=None, gt=0, description='Optional cap on the total number of matches returned across all files. Leave unset to use the configured default. When the cap is hit, results are truncated and a note says so; narrow the pattern or path to see the rest.')
```

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/fcd20d61f2fee5c66257378e66e52e8aac9a3de8/libs/deepagents/deepagents/middleware/filesystem.py#L1577)
