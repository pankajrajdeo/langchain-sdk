---
title: "SyncQueue"
description: "Unbounded FIFO queue with a waiter() method. Adapted from pure Python implementation of queue.SimpleQueue."
source: "https://reference.langchain.com/python/langgraph/_internal/_queue/SyncQueue"
category: "reference"
tags: [reference, langgraph, internal, queue, syncqueue]
---

# SyncQueue

> **Class** in `langgraph`

📖 [View in docs](https://reference.langchain.com/python/langgraph/_internal/_queue/SyncQueue)

Unbounded FIFO queue with a waiter() method.
Adapted from pure Python implementation of queue.SimpleQueue.

## Signature

```python
SyncQueue(
    self,
)
```

## Constructors

```python
__init__(
    self,
)
```

## Methods

- [`put()`](https://reference.langchain.com/python/langgraph/_internal/_queue/SyncQueue/put)
- [`get()`](https://reference.langchain.com/python/langgraph/_internal/_queue/SyncQueue/get)
- [`waiter()`](https://reference.langchain.com/python/langgraph/_internal/_queue/SyncQueue/waiter)
- [`empty()`](https://reference.langchain.com/python/langgraph/_internal/_queue/SyncQueue/empty)
- [`qsize()`](https://reference.langchain.com/python/langgraph/_internal/_queue/SyncQueue/qsize)

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/288f4046d72b2af31b1c5a9b3b8f5ce6a97ed0db/libs/langgraph/langgraph/_internal/_queue.py#L44)
