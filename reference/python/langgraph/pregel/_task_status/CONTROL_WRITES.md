---
title: "CONTROL_WRITES"
description: "Channels that describe what happened to a task rather than what it produced."
source: "https://reference.langchain.com/python/langgraph/pregel/_task_status/CONTROL_WRITES"
category: "reference"
tags: [reference, langgraph, pregel, task_status, control_writes]
---

# CONTROL_WRITES

> **Attribute** in `langgraph`

📖 [View in docs](https://reference.langchain.com/python/langgraph/pregel/_task_status/CONTROL_WRITES)

Channels that describe what happened to a task rather than what it produced.

## Signature

```python
CONTROL_WRITES = frozenset((ERROR, ERROR_SOURCE_NODE, INTERRUPT, RESUME))
```

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/2d0dc8c66c5b11e74e58dbe7fa01a09b28158d26/libs/langgraph/langgraph/pregel/_task_status.py#L71)
