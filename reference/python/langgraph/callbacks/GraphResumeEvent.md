---
title: "GraphResumeEvent"
description: "Graph lifecycle event emitted when execution resumes from a checkpoint."
source: "https://reference.langchain.com/python/langgraph/callbacks/GraphResumeEvent"
category: "reference"
tags: [reference, langgraph, callbacks, graphresumeevent]
---

# GraphResumeEvent

> **Class** in `langgraph`

📖 [View in docs](https://reference.langchain.com/python/langgraph/callbacks/GraphResumeEvent)

Graph lifecycle event emitted when execution resumes from a checkpoint.

## Signature

```python
GraphResumeEvent(
    self,
    run_id: UUID | None,
    status: GraphLifecycleStatus,
    checkpoint_id: str,
    checkpoint_ns: tuple[str, ...],
)
```

## Constructors

```python
__init__(
    self,
    run_id: UUID | None,
    status: GraphLifecycleStatus,
    checkpoint_id: str,
    checkpoint_ns: tuple[str, ...],
) -> None
```

| Name | Type |
|------|------|
| `run_id` | `UUID \| None` |
| `status` | `GraphLifecycleStatus` |
| `checkpoint_id` | `str` |
| `checkpoint_ns` | `tuple[str, ...]` |

## Properties

- `run_id`
- `status`
- `checkpoint_id`
- `checkpoint_ns`

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/288f4046d72b2af31b1c5a9b3b8f5ce6a97ed0db/libs/langgraph/langgraph/callbacks.py#L62)
