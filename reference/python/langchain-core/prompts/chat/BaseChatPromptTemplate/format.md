---
title: "format"
description: "Format the chat template into a string."
source: "https://reference.langchain.com/python/langchain-core/prompts/chat/BaseChatPromptTemplate/format"
category: "reference"
tags: [reference, langchain-core, prompts, chat, basechatprompttemplate, format]
---

# format

> **Method** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/prompts/chat/BaseChatPromptTemplate/format)

Format the chat template into a string.

## Signature

```python
format(
    self,
    kwargs: Any = {},
) -> str
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `**kwargs` | `Any` | No | Keyword arguments to use for filling in template variables in all the template messages in this chat template. (default: `{}`) |

## Returns

`str`

Formatted string.

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/7f785342578c8a3b0353fdf2fa25438c57c8f84c/libs/core/langchain_core/prompts/chat.py#L704)
