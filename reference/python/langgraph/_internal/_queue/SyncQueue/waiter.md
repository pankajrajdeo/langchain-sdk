---
title: "waiter"
description: "Return a future that resolves once an item maybe is available, without consuming it or occupying a thread while waiting."
source: "https://reference.langchain.com/python/langgraph/_internal/_queue/SyncQueue/waiter"
category: "reference"
tags: [reference, langgraph, internal, queue, syncqueue, waiter]
---

# waiter

> **Method** in `langgraph`

📖 [View in docs](https://reference.langchain.com/python/langgraph/_internal/_queue/SyncQueue/waiter)

Return a future that resolves once an item maybe is available,
without consuming it or occupying a thread while waiting.

## Signature

```python
waiter(
    self,
) -> concurrent.futures.Future[None]
```

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/07eb85e580a8cb5611dd9a87672a84a9bb6cb39d/libs/langgraph/langgraph/_internal/_queue.py#L89)
