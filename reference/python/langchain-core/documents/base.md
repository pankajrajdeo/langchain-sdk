---
title: "base"
description: "Base classes for media and documents."
source: "https://reference.langchain.com/python/langchain-core/documents/base"
category: "reference"
tags: [reference, langchain-core, documents, base]
---

# base

> **Module** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/documents/base)

Base classes for media and documents.

This module contains core abstractions for **data retrieval and processing workflows**:

- `BaseMedia`: Base class providing `id` and `metadata` fields
- `Blob`: Raw data loading (files, binary data) - used by document loaders
- `Document`: Text content for retrieval (RAG, vector stores, semantic search)

!!! note "Not for LLM chat messages"

    These classes are for data processing pipelines, not LLM I/O. For multimodal
    content in chat messages (images, audio in conversations), see
    `langchain.messages` content blocks instead.

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/a561b67a812d4c5d4fb6fc2a108e7da8d6a1c68e/libs/core/langchain_core/documents/base.py)
