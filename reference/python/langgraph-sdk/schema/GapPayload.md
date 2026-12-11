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

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/ccf8409396af28493c2bfb15a79406dabb408c31/libs/sdk-py/langgraph_sdk/schema.py#L760)
