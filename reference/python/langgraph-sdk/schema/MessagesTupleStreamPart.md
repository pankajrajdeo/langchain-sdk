---
title: "MessagesTupleStreamPart"
description: "Stream part emitted for stream_mode=\"messages\" (raw message+metadata pair)."
source: "https://reference.langchain.com/python/langgraph-sdk/schema/MessagesTupleStreamPart"
category: "reference"
tags: [reference, langgraph-sdk, schema, messagestuplestreampart]
---

# MessagesTupleStreamPart

> **Class** in `langgraph_sdk`

📖 [View in docs](https://reference.langchain.com/python/langgraph-sdk/schema/MessagesTupleStreamPart)

Stream part emitted for `stream_mode="messages"` (raw message+metadata pair).

## Signature

```python
MessagesTupleStreamPart()
```

## Extends

- `TypedDict`

## Constructors

```python
__init__(
    type: Literal['messages'],
    ns: list[str],
    data: list[dict[str, Any]],
)
```

| Name | Type |
|------|------|
| `type` | `Literal['messages']` |
| `ns` | `list[str]` |
| `data` | `list[dict[str, Any]]` |

## Properties

- `type`
- `ns`
- `data`

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/9dc953d76f84bc1428b9ede9f70f5afcc22602c4/libs/sdk-py/langgraph_sdk/schema.py#L835)
