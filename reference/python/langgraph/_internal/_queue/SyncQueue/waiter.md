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

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/65bed23467d94dfb9e20b023582f33731acae022/libs/langgraph/langgraph/_internal/_queue.py#L89)
