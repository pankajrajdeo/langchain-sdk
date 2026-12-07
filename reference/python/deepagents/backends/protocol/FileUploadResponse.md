---
title: "FileUploadResponse"
description: "Result of a single file upload operation."
source: "https://reference.langchain.com/python/deepagents/backends/protocol/FileUploadResponse"
category: "reference"
tags: [reference, deepagents, backends, protocol, fileuploadresponse]
---

# FileUploadResponse

> **Class** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/backends/protocol/FileUploadResponse)

Result of a single file upload operation.

The response is designed to allow partial success in batch operations.

The errors are standardized using `FileOperationError` literals for certain
recoverable conditions for use cases that involve LLMs performing
file operations.

## Signature

```python
FileUploadResponse(
    self,
    path: str,
    error: FileOperationError | str | None = None,
)
```

## Constructors

```python
__init__(
    self,
    path: str,
    error: FileOperationError | str | None = None,
) -> None
```

| Name | Type |
|------|------|
| `path` | `str` |
| `error` | `FileOperationError \| str \| None` |

## Properties

- `path`
- `error`

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/1d7190f4b0456cc6205d535acfeb22d2a47e4d48/libs/deepagents/deepagents/backends/protocol.py#L97)
