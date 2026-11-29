---
title: "create_file_data"
description: "Create a FileData object with timestamps."
source: "https://reference.langchain.com/python/deepagents/backends/context_hub/create_file_data"
category: "reference"
tags: [reference, deepagents, backends, context_hub, create_file_data]
---

# create_file_data

> **Function** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/backends/utils/create_file_data)

Create a `FileData` object with timestamps.

## Signature

```python
create_file_data(
    content: str,
    created_at: str | None = None,
    encoding: str = 'utf-8',
) -> FileData
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `content` | `str` | Yes | File content as string (plain text or base64-encoded binary). Text that cannot be encoded as UTF-8 is stored as described in `_encodable_text`. |
| `created_at` | `str \| None` | No | Optional creation timestamp (ISO format). (default: `None`) |
| `encoding` | `str` | No | Content encoding — `"utf-8"` for text, `"base64"` for binary. (default: `'utf-8'`) |

## Returns

`FileData`

FileD`ata dict with content, encoding, and timestamps.

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/f64ab00614b641e5d939222103456c29b16f6215/libs/deepagents/deepagents/backends/utils.py#L528)
