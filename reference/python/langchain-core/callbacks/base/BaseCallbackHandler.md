---
title: "BaseCallbackHandler"
description: "Base callback handler."
source: "https://reference.langchain.com/python/langchain-core/callbacks/base/BaseCallbackHandler"
category: "reference"
tags: [reference, langchain-core, callbacks, base, basecallbackhandler]
---

# BaseCallbackHandler

> **Class** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/callbacks/base/BaseCallbackHandler)

Base callback handler.

## Signature

```python
BaseCallbackHandler()
```

## Extends

- `LLMManagerMixin`
- `ChainManagerMixin`
- `ToolManagerMixin`
- `RetrieverManagerMixin`
- `CallbackManagerMixin`
- `RunManagerMixin`

## Properties

- `raise_error`
- `run_inline`
- `ignore_llm`
- `ignore_retry`
- `ignore_chain`
- `ignore_agent`
- `ignore_retriever`
- `ignore_chat_model`
- `ignore_custom_event`

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/a561b67a812d4c5d4fb6fc2a108e7da8d6a1c68e/libs/core/langchain_core/callbacks/base.py#L498)
