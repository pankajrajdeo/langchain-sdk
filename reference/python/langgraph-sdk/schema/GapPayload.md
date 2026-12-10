---
title: "GapPayload"
description: "Payload for the gap control event."
source: "https://reference.langchain.com/python/langgraph-sdk/schema/GapPayload"
category: "reference"
tags: [reference, langgraph-sdk, schema, gappayload]
---

# GapPayload

> **Class** in `langgraph_sdk`

📖 [View in docs](https://reference.langchain.com/python/langgraph-sdk/schema/GapPayload)

Payload for the `gap` control event.

## Signature

```python
GapPayload()
```

## Extends

- `TypedDict`

## Constructors

```python
__init__(
    reason: Literal['expired', 'unknown_id', 'too_large'],
    mode: NotRequired[str],
)
```

| Name | Type |
|------|------|
| `reason` | `Literal['expired', 'unknown_id', 'too_large']` |
| `mode` | `NotRequired[str]` |

## Properties

- `reason`
- `mode`

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/9dc953d76f84bc1428b9ede9f70f5afcc22602c4/libs/sdk-py/langgraph_sdk/schema.py#L760)
