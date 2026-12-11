---
title: "ToolDisclosure"
description: "The tools one model call discloses mid-conversation, and where each is anchored."
source: "https://reference.langchain.com/python/deepagents/middleware/_tool_disclosure/ToolDisclosure"
category: "reference"
tags: [reference, deepagents, middleware, tool_disclosure, tooldisclosure]
---

# ToolDisclosure

> **Class** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/middleware/_tool_disclosure/ToolDisclosure)

The tools one model call discloses mid-conversation, and where each is anchored.

## Signature

```python
ToolDisclosure(
    self,
    deferred: dict[str, BaseTool] = dict(),
    added: dict[str, BaseTool] = dict(),
    anchors: dict[str, int] = dict(),
)
```

## Constructors

```python
__init__(
    self,
    deferred: dict[str, BaseTool] = dict(),
    added: dict[str, BaseTool] = dict(),
    anchors: dict[str, int] = dict(),
) -> None
```

| Name | Type |
|------|------|
| `deferred` | `dict[str, BaseTool]` |
| `added` | `dict[str, BaseTool]` |
| `anchors` | `dict[str, int]` |

## Properties

- `deferred`
- `added`
- `anchors`

## Methods

- [`tools()`](https://reference.langchain.com/python/deepagents/middleware/_tool_disclosure/ToolDisclosure/tools)
- [`discard()`](https://reference.langchain.com/python/deepagents/middleware/_tool_disclosure/ToolDisclosure/discard)

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/fcd20d61f2fee5c66257378e66e52e8aac9a3de8/libs/deepagents/deepagents/middleware/_tool_disclosure.py#L49)
