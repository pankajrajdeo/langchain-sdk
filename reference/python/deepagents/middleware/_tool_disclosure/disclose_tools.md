---
title: "disclose_tools"
description: "Return request disclosing disclosure's tools."
source: "https://reference.langchain.com/python/deepagents/middleware/_tool_disclosure/disclose_tools"
category: "reference"
tags: [reference, deepagents, middleware, tool_disclosure, disclose_tools]
---

# disclose_tools

> **Function** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/middleware/_tool_disclosure/disclose_tools)

Return `request` disclosing `disclosure`'s tools.

Tools whose schema the provider would reject are first discarded from
`disclosure`, so it ends up equal to what the model is shown. The rest are
placed inline when the model takes tools mid-conversation, and bound in
`request.tools` otherwise, which changes the cached prefix.

## Signature

```python
disclose_tools(
    request: ModelRequest[ContextT],
    disclosure: ToolDisclosure,
) -> ModelRequest[ContextT]
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `request` | `ModelRequest[ContextT]` | Yes | The model request to disclose the tools to. |
| `disclosure` | `ToolDisclosure` | Yes | The tools to disclose and their anchors. Modified in place. |

## Returns

`ModelRequest[ContextT]`

The request to send.

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/fcd20d61f2fee5c66257378e66e52e8aac9a3de8/libs/deepagents/deepagents/middleware/_tool_disclosure.py#L72)
