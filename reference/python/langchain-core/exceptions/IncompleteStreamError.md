---
title: "IncompleteStreamError"
description: "Exception raised when a streamed response ends without a finish signal."
source: "https://reference.langchain.com/python/langchain-core/exceptions/IncompleteStreamError"
category: "reference"
tags: [reference, langchain-core, exceptions, incompletestreamerror]
---

# IncompleteStreamError

> **Class** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/exceptions/IncompleteStreamError)

Exception raised when a streamed response ends without a finish signal.

A provider can close a stream early without sending an error, for example
when a connection drops partway through a response. The chunks received
so far would otherwise be returned as a complete message, so an agent can
mistake a truncated reply for a final answer.

Chat models raise this when `require_finish_signal` is enabled and no
chunk carried a finish reason. Retrying the same request may succeed.

!!! version-added "Added in `langchain-core` 1.9.3"

## Signature

```python
IncompleteStreamError(
    self,
    message: str = 'Stream ended without a finish signal',
    *,
    raw_message: BaseMessage | None = None,
)
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `message` | `str` | No | Error message. (default: `'Stream ended without a finish signal'`) |
| `raw_message` | `BaseMessage \| None` | No | The partial message assembled from the chunks received before the stream ended, if any. (default: `None`) |

## Extends

- `ModelError`

## Constructors

```python
__init__(
    self,
    message: str = 'Stream ended without a finish signal',
    *,
    raw_message: BaseMessage | None = None,
) -> None
```

| Name | Type |
|------|------|
| `message` | `str` |
| `raw_message` | `BaseMessage \| None` |

## Properties

- `is_retryable`
- `raw_message`

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/4ff349f6f030ec4b6aefb0813f65077980d0b283/libs/core/langchain_core/exceptions.py#L207)
