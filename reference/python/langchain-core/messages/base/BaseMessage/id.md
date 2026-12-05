---
title: "id"
description: "A unique identifier for the message."
source: "https://reference.langchain.com/python/langchain-core/messages/base/BaseMessage/id"
category: "reference"
tags: [reference, langchain-core, messages, base, basemessage, id]
---

# id

> **Attribute** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/messages/base/BaseMessage/id)

A unique identifier for the message.

Defaults to an auto-generated `lc_<uuid4>` id. Chat models replace it with the
provider's id or `lc_run--<run id>`. Messages loaded or converted from data
without an id keep `id=None`.

## Signature

```python
id: str | None = Field(default_factory=lambda: ensure_id(None), coerce_numbers_to_str=True)
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/5069bb328ccc4fbb853ebd8c53556301f1274cf0/libs/core/langchain_core/messages/base.py#L135)
