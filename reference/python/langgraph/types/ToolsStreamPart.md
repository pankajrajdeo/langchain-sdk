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

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/07eb85e580a8cb5611dd9a87672a84a9bb6cb39d/libs/langgraph/langgraph/types.py#L408)
