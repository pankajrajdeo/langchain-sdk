---
title: "require_finish_signal"
description: "Whether to raise when a streamed response ends without a finish signal."
source: "https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/require_finish_signal"
category: "reference"
tags: [reference, langchain-core, language_models, chat_models, basechatmodel, require_finish_signal]
---

# require_finish_signal

> **Attribute** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/language_models/chat_models/BaseChatModel/require_finish_signal)

Whether to raise when a streamed response ends without a finish signal.

A provider can close a stream early without sending an error. Without this
check, the chunks received so far are returned as a complete message.

- If `True`, raise `IncompleteStreamError` when a stream ends without any
    chunk carrying `finish_reason`, `normalized_finish_reason` or
    `finish_state` in its response metadata.
- If `False`, never raise.
- If `None` (Default), use the integration's default. Integrations whose
    APIs always end a stream with a finish signal enable the check;
    others leave it off.

Only set it to `True` for models that always send a finish reason. When set
to `True`, if a model doesn't send one, every stream raises.

Set it to `False` for servers that do not send a finish reason, such as
some OpenAI-compatible endpoints.

!!! version-added "Added in `langchain-core` 1.9.3"

## Signature

```python
require_finish_signal: bool | None = None
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/4ff349f6f030ec4b6aefb0813f65077980d0b283/libs/core/langchain_core/language_models/chat_models.py#L423)
