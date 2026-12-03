---
title: "ToolsStreamPart"
description: "Stream part emitted for stream_mode=\"tools\"."
source: "https://reference.langchain.com/python/langgraph/types/ToolsStreamPart"
category: "reference"
tags: [reference, langgraph, types, toolsstreampart]
---

# ToolsStreamPart

> **Class** in `langgraph`

📖 [View in docs](https://reference.langchain.com/python/langgraph/types/ToolsStreamPart)

Stream part emitted for `stream_mode="tools"`.

`data` is a `ToolsPayload`: one of the `tool-started`,
`tool-output-delta`, `tool-finished` and `tool-error` events,
told apart by its `event` key.

## Signature

```python
ToolsStreamPart()
```

## Extends

- `TypedDict`

## Constructors

```python
__init__(
    type: Literal['tools'],
    ns: tuple[str, ...],
    data: ToolsPayload,
)
```

| Name | Type |
|------|------|
| `type` | `Literal['tools']` |
| `ns` | `tuple[str, ...]` |
| `data` | `ToolsPayload` |

## Properties

- `type`
- `ns`
- `data`

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/c8a9bdda08070810f3f138f7d8f86236adc9a3bd/libs/langgraph/langgraph/types.py#L409)
