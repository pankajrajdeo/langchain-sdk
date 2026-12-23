---
title: "GraphRecursionError"
description: "Raised when the graph has exhausted the maximum number of steps."
source: "https://reference.langchain.com/python/langgraph/errors/GraphRecursionError"
category: "reference"
tags: [reference, langgraph, errors, graphrecursionerror]
---

# GraphRecursionError

> **Class** in `langgraph`

📖 [View in docs](https://reference.langchain.com/python/langgraph/errors/GraphRecursionError)

Raised when the graph has exhausted the maximum number of steps.

This prevents infinite loops. To increase the maximum number of steps,
run your graph with a config specifying a higher `recursion_limit`.

Troubleshooting guides:

- [`GRAPH_RECURSION_LIMIT`](../../../../langgraph/GRAPH_RECURSION_LIMIT.md)

Examples:

    graph = builder.compile()
    graph.invoke(
        {"messages": [("user", "Hello, world!")]},
        # The config is the second positional argument
        {"recursion_limit": 1000},
    )

## Signature

```python
GraphRecursionError()
```

## Extends

- `RecursionError`

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/2d0dc8c66c5b11e74e58dbe7fa01a09b28158d26/libs/langgraph/langgraph/errors.py#L69)
