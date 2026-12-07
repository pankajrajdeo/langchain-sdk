---
title: "truncate_if_too_long"
description: "Truncate list or string result if it exceeds token limit (rough estimate: 4 chars/token)."
source: "https://reference.langchain.com/python/deepagents/middleware/filesystem/truncate_if_too_long"
category: "reference"
tags: [reference, deepagents, middleware, filesystem, truncate_if_too_long]
---

# truncate_if_too_long

> **Function** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/backends/utils/truncate_if_too_long)

Truncate list or string result if it exceeds token limit (rough estimate: 4 chars/token).

## Signature

```python
truncate_if_too_long(
    result: list[str] | str,
) -> list[str] | str
```

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/1d7190f4b0456cc6205d535acfeb22d2a47e4d48/libs/deepagents/deepagents/backends/utils.py#L783)
