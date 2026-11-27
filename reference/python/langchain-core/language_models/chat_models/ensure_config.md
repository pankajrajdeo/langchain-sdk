---
title: "ensure_config"
description: "Ensure that a config is a dict with all keys present."
source: "https://reference.langchain.com/python/langchain-core/language_models/chat_models/ensure_config"
category: "reference"
tags: [reference, langchain-core, language_models, chat_models, ensure_config]
---

# ensure_config

> **Function** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/runnables/config/ensure_config)

Ensure that a config is a dict with all keys present.

## Signature

```python
ensure_config(
    config: RunnableConfig | None = None,
) -> RunnableConfig
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `config` | `RunnableConfig \| None` | No | The config to ensure. (default: `None`) |

## Returns

`RunnableConfig`

The ensured config.

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/a2d98c255a705e577019bd7b747c5073747e25b5/libs/core/langchain_core/runnables/config.py#L255)
