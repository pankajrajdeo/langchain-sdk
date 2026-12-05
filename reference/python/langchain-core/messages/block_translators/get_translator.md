---
title: "get_translator"
description: "Get the translator functions for a provider."
source: "https://reference.langchain.com/python/langchain-core/messages/block_translators/get_translator"
category: "reference"
tags: [reference, langchain-core, messages, block_translators, get_translator]
---

# get_translator

> **Function** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/messages/block_translators/get_translator)

Get the translator functions for a provider.

Hyphens in `provider` also match underscores, so messages labeled with the
hyphenated provider names LangChain.js uses (e.g. `'google-genai'`) resolve to the
same translator as `'google_genai'`.

## Signature

```python
get_translator(
    provider: str,
) -> dict[str, Callable[..., list[types.ContentBlock]]] | None
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `provider` | `str` | Yes | The model provider name. |

## Returns

`dict[str, Callable[..., list[types.ContentBlock]]] | None`

Dictionary with `'translate_content'` and `'translate_content_chunk'`

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/5069bb328ccc4fbb853ebd8c53556301f1274cf0/libs/core/langchain_core/messages/block_translators/__init__.py#L57)
