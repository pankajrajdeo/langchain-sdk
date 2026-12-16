---
title: "Document"
description: "Class for storing a piece of text and associated metadata."
source: "https://reference.langchain.com/python/langchain-core/documents/base/Document"
category: "reference"
tags: [reference, langchain-core, documents, base, document]
---

# Document

> **Class** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/documents/base/Document)

Class for storing a piece of text and associated metadata.

!!! note

    `Document` is for **retrieval workflows**, not chat I/O. For sending text
    to an LLM in a conversation, use message types from `langchain.messages`.

## Signature

```python
Document(
    self,
    page_content: str,
    kwargs: Any = {},
)
```

## Description

**Example:**

```python
from langchain_core.documents import Document

document = Document(
    page_content="Hello, world!", metadata={"source": "https://example.com"}
)
```

## Extends

- `BaseMedia`

## Constructors

```python
__init__(
    self,
    page_content: str,
    kwargs: Any = {},
) -> None
```

| Name | Type |
|------|------|
| `page_content` | `str` |
| `kwargs` | `Any` |

## Properties

- `page_content`
- `type`

## Methods

- [`is_lc_serializable()`](https://reference.langchain.com/python/langchain-core/documents/base/Document/is_lc_serializable)
- [`get_lc_namespace()`](https://reference.langchain.com/python/langchain-core/documents/base/Document/get_lc_namespace)

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/7f785342578c8a3b0353fdf2fa25438c57c8f84c/libs/core/langchain_core/documents/base.py#L288)
