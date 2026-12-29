---
title: "output"
description: "The output of the Runnable that generated the event."
source: "https://reference.langchain.com/python/langchain-core/runnables/schema/EventData/output"
category: "reference"
tags: [reference, langchain-core, runnables, schema, eventdata, output]
---

# output

> **Attribute** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/runnables/schema/EventData/output)

The output of the `Runnable` that generated the event.

Outputs will only be available at the *END* of the `Runnable`.

For most `Runnable` objects, this field can be inferred from the `chunk` field,
though there might be some exceptions for special a cased `Runnable` (e.g., like
chat models), which may return more information.

## Signature

```python
output: Any
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/a561b67a812d4c5d4fb6fc2a108e7da8d6a1c68e/libs/core/langchain_core/runnables/schema.py#L33)
