---
title: "trim_first_node"
description: "Remove the first node if it exists and has a single outgoing edge."
source: "https://reference.langchain.com/python/langchain-core/runnables/graph/Graph/trim_first_node"
category: "reference"
tags: [reference, langchain-core, runnables, graph, trim_first_node]
---

# trim_first_node

> **Method** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/runnables/graph/Graph/trim_first_node)

Remove the first node if it exists and has a single outgoing edge.

i.e., if removing it would not leave the graph without a "first" node.

## Signature

```python
trim_first_node(
    self,
) -> None
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/7f785342578c8a3b0353fdf2fa25438c57c8f84c/libs/core/langchain_core/runnables/graph.py#L486)
