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

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/7f785342578c8a3b0353fdf2fa25438c57c8f84c/libs/core/langchain_core/documents/base.py)
