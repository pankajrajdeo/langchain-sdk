---
title: "prepare_request"
description: "Shape a model request for this step's searchable catalog."
source: "https://reference.langchain.com/python/langchain/agents/middleware/tool_search/ToolSearchMiddleware/prepare_request"
category: "reference"
tags: [reference, langchain, agents, middleware, tool_search, toolsearchmiddleware, prepare_request]
---

# prepare_request

> **Method** in `langchain`

📖 [View in docs](https://reference.langchain.com/python/langchain/agents/middleware/tool_search/ToolSearchMiddleware/prepare_request)

Shape a model request for this step's searchable catalog.

Override to adjust the request or the catalog before tool search shapes
the request, then call `super().prepare_request`. An empty catalog hides
nothing and makes every tool on the request visible. With `"native"`, it
also adds no provider search tool, which turns search off for the call.
Other modes keep `tool_search`, and `call_tool` in dispatch mode, on the
request. The `tool_search` tool computes its own catalog, so changing the
catalog here changes only the model request.

## Signature

```python
prepare_request(
    self,
    request: ModelRequest[ContextT],
    catalog: Mapping[str, BaseTool],
) -> ModelRequest[ContextT]
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `request` | `ModelRequest[ContextT]` | Yes | The model request before tool search changes it. |
| `catalog` | `Mapping[str, BaseTool]` | Yes | The searchable tools for this step, by name. |

## Returns

`ModelRequest[ContextT]`

The request to send to the model.

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/46707462845632924d7f262f80ca8eac9cd3a557/libs/langchain_v1/langchain/agents/middleware/tool_search.py#L805)
