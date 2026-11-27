---
title: "get_graph"
description: "Get the graph representation of the Runnable."
source: "https://reference.langchain.com/python/langchain-core/runnables/base/RunnableParallel/get_graph"
category: "reference"
tags: [reference, langchain-core, runnables, base, runnableparallel, get_graph]
---

# get_graph

> **Method** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/runnables/base/RunnableParallel/get_graph)

Get the graph representation of the `Runnable`.

## Signature

```python
get_graph(
    self,
    config: RunnableConfig | None = None,
) -> Graph
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `config` | `RunnableConfig \| None` | No | The config to use. (default: `None`) |

## Returns

`Graph`

The graph representation of the `Runnable`.

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/a2d98c255a705e577019bd7b747c5073747e25b5/libs/core/langchain_core/runnables/base.py#L4116)
