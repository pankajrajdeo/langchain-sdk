---
title: "stream"
description: "Open a v3 thread-centric streaming session."
source: "https://reference.langchain.com/python/langgraph-sdk/_sync/threads/SyncThreadsClient/stream"
category: "reference"
tags: [reference, langgraph-sdk, sync, threads, syncthreadsclient, stream]
---

# stream

> **Method** in `langgraph_sdk`

📖 [View in docs](https://reference.langchain.com/python/langgraph-sdk/_sync/threads/SyncThreadsClient/stream)

Open a v3 thread-centric streaming session.

!!! warning "Deprecated"
    `client.threads.stream()` is deprecated and will be removed in
    langgraph-sdk 0.5.0. Use `client.runs.stream()` to start a run and
    stream it, `client.runs.join_stream()` to rejoin a run's stream, or
    `client.threads.join_stream()` to follow every run on a thread. See
    the [migration guide](../../../../../../migrate/event-streaming.md).

## Signature

```python
stream(
    self,
    thread_id: str | None = None,
    *,
    assistant_id: str,
    headers: Mapping[str, str] | None = None,
    run_start_timeout: float | None = None,
    transport: Literal['sse', 'websocket'] = 'sse',
) -> SyncThreadStream
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `thread_id` | `str \| None` | No | optional explicit thread identifier. Defaults to a fresh UUIDv4. (default: `None`) |
| `assistant_id` | `str` | Yes | assistant the run will use. Required. |
| `headers` | `Mapping[str, str] \| None` | No | optional headers forwarded on every command and SSE request for this stream session. (default: `None`) |
| `transport` | `Literal['sse', 'websocket']` | No | event transport to use, `"sse"` (default) or `"websocket"`. (default: `'sse'`) |

## Returns

`SyncThreadStream`

A `SyncThreadStream` to use as a context manager.

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/288f4046d72b2af31b1c5a9b3b8f5ce6a97ed0db/libs/sdk-py/langgraph_sdk/_sync/threads.py#L754)
