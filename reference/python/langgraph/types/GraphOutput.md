---
title: "GraphOutput"
description: "Typed container returned by invoke() / ainvoke() with version=\"v2\"."
source: "https://reference.langchain.com/python/langgraph/types/GraphOutput"
category: "reference"
tags: [reference, langgraph, types, graphoutput]
---

# GraphOutput

> **Class** in `langgraph`

📖 [View in docs](https://reference.langchain.com/python/langgraph/types/GraphOutput)

Typed container returned by `invoke()` / `ainvoke()` with `version="v2"`.

## Signature

```python
GraphOutput(
    self,
    value: OutputT,
    interrupts: tuple[Interrupt, ...] = (),
)
```

## Extends

- `Generic[OutputT]`

## Constructors

```python
__init__(
    self,
    value: OutputT,
    interrupts: tuple[Interrupt, ...] = (),
) -> None
```

| Name | Type |
|------|------|
| `value` | `OutputT` |
| `interrupts` | `tuple[Interrupt, ...]` |

## Properties

- `value`
- `interrupts`

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/c8a9bdda08070810f3f138f7d8f86236adc9a3bd/libs/langgraph/langgraph/types.py#L450)
