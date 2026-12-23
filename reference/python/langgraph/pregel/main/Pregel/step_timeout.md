---
title: "step_timeout"
description: "Maximum time for a step to complete, in seconds."
source: "https://reference.langchain.com/python/langgraph/pregel/main/Pregel/step_timeout"
category: "reference"
tags: [reference, langgraph, pregel, main, step_timeout]
---

# step_timeout

> **Attribute** in `langgraph`

📖 [View in docs](https://reference.langchain.com/python/langgraph/pregel/main/Pregel/step_timeout)

Maximum time for a step to complete, in seconds.

Enforced by `ainvoke()` and `astream()`, which cancel the step's async nodes
at the deadline and raise `TimeoutError`. A sync node is not stopped: it keeps
running in a worker thread until it returns.

`invoke()` and `stream()` can't stop a running node, so they raise
`TimeoutError` only once the step's nodes return. Using `step_timeout` with
them is deprecated and will raise an error in LangGraph 1.4.

## Signature

```python
step_timeout: float | None = step_timeout
```

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/2d0dc8c66c5b11e74e58dbe7fa01a09b28158d26/libs/langgraph/langgraph/pregel/main.py#L852)
