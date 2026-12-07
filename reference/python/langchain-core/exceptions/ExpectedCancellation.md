---
title: "ExpectedCancellation"
description: "Cancel message for a task that is stopped on purpose."
source: "https://reference.langchain.com/python/langchain-core/exceptions/ExpectedCancellation"
category: "reference"
tags: [reference, langchain-core, exceptions, expectedcancellation]
---

# ExpectedCancellation

> **Class** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/exceptions/ExpectedCancellation)

Cancel message for a task that is stopped on purpose.

Pass it to `task.cancel()`. `LangChainTracer` then ends the run with the
explicit status `cancelled` instead of a plain error. Subclass it to name a
specific reason (user stop, supersede, rollback).

A bare `CancelledError`, a timeout or a shutdown cancel carry no marker and
stay errors. The marker must be the cancel message itself (`args[0]` of the
`CancelledError`); one wrapped inside another exception is not detected.

```python
task.cancel(msg=ExpectedCancellation("user interrupt"))
```

## Signature

```python
ExpectedCancellation()
```

## Extends

- `Exception`

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/e11ad78ae947025a0d280b114a5a1736baf09f3b/libs/core/langchain_core/exceptions.py#L20)
