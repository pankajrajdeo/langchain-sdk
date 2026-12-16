---
title: "tool_call"
description: "Create a tool call."
source: "https://reference.langchain.com/python/langchain-core/messages/tool/tool_call"
category: "reference"
tags: [reference, langchain-core, messages, tool, tool_call]
---

# tool_call

> **Function** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/messages/tool/tool_call)

Create a tool call.

## Signature

```python
tool_call(
    *,
    name: str,
    args: dict[str, Any],
    id: str | None,
) -> ToolCall
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `name` | `str` | Yes | The name of the tool to be called. |
| `args` | `dict[str, Any]` | Yes | The arguments to the tool call as a dictionary. |
| `id` | `str \| None` | Yes | An identifier associated with the tool call. |

## Returns

`ToolCall`

The created tool call.

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/7f785342578c8a3b0353fdf2fa25438c57c8f84c/libs/core/langchain_core/messages/tool.py#L242)
