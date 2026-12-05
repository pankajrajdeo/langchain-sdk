---
title: "messages_equal_ignoring_ids"
description: "Compare two messages, or two sequences of messages, ignoring id."
source: "https://reference.langchain.com/python/langchain-core/messages/utils/messages_equal_ignoring_ids"
category: "reference"
tags: [reference, langchain-core, messages, utils, messages_equal_ignoring_ids]
---

# messages_equal_ignoring_ids

> **Function** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/messages/utils/messages_equal_ignoring_ids)

Compare two messages, or two sequences of messages, ignoring `id`.

`==` on messages compares every field, including `id`. Use this in tests that
compare a result with freshly built messages, whose ids differ.

## Signature

```python
messages_equal_ignoring_ids(
    left: BaseMessage | Sequence[BaseMessage],
    right: BaseMessage | Sequence[BaseMessage],
) -> bool
```

## Description

**Example:**

```python
from langchain_core.messages import HumanMessage, messages_equal_ignoring_ids

assert messages_equal_ignoring_ids(
    HumanMessage("hi", id="a"), HumanMessage("hi", id="b")
)
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `left` | `BaseMessage \| Sequence[BaseMessage]` | Yes | A message or a sequence of messages. |
| `right` | `BaseMessage \| Sequence[BaseMessage]` | Yes | A message or a sequence of messages. |

## Returns

`bool`

`True` if both sides are equal once `id` is ignored, `False` otherwise.

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/5069bb328ccc4fbb853ebd8c53556301f1274cf0/libs/core/langchain_core/messages/utils.py#L598)
