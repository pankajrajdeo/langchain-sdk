---
title: "Action"
description: "Represents an action with a name and args."
source: "https://reference.langchain.com/python/langchain/agents/middleware/human_in_the_loop/Action"
category: "reference"
tags: [reference, langchain, agents, middleware, human_in_the_loop, action]
---

# Action

> **Class** in `langchain`

📖 [View in docs](https://reference.langchain.com/python/langchain/agents/middleware/human_in_the_loop/Action)

Represents an action with a name and args.

## Signature

```python
Action()
```

## Extends

- `TypedDict`

## Constructors

```python
__init__(
    name: str,
    args: dict[str, Any],
)
```

| Name | Type |
|------|------|
| `name` | `str` |
| `args` | `dict[str, Any]` |

## Properties

- `name`
- `args`

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/10e49245bf80fac129416d3857e21cc03abd7db8/libs/langchain_v1/langchain/agents/middleware/human_in_the_loop.py#L64)
