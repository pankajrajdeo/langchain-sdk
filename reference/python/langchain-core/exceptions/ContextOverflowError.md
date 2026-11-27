---
title: "ContextOverflowError"
description: "Exception raised when input exceeds the model's context limit."
source: "https://reference.langchain.com/python/langchain-core/exceptions/ContextOverflowError"
category: "reference"
tags: [reference, langchain-core, exceptions, contextoverflowerror]
---

# ContextOverflowError

> **Class** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/exceptions/ContextOverflowError)

Exception raised when input exceeds the model's context limit.

This exception is raised by chat models when the input tokens exceed
the maximum context window supported by the model.

## Signature

```python
ContextOverflowError()
```

## Extends

- `ModelError`

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/a2d98c255a705e577019bd7b747c5073747e25b5/libs/core/langchain_core/exceptions.py#L129)
