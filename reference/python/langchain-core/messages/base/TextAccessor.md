---
title: "TextAccessor"
description: "String-like object that supports both property and method access patterns."
source: "https://reference.langchain.com/python/langchain-core/messages/base/TextAccessor"
category: "reference"
tags: [reference, langchain-core, messages, base, textaccessor]
---

# TextAccessor

> **Class** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/messages/base/TextAccessor)

String-like object that supports both property and method access patterns.

Exists to maintain backward compatibility while transitioning from method-based to
property-based text access in message objects. In LangChain <v1.0, message text was
accessed via `.text()` method calls. In v1.0=<, the preferred pattern is property
access via `.text`.

Rather than breaking existing code immediately, `TextAccessor` allows both
patterns:
- Modern property access: `message.text` (returns string directly)
- Legacy method access: `message.text()` (callable, emits deprecation warning)

## Signature

```python
TextAccessor(
    cls,
    value: str,
)
```

## Extends

- `str`

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/a561b67a812d4c5d4fb6fc2a108e7da8d6a1c68e/libs/core/langchain_core/messages/base.py#L48)
