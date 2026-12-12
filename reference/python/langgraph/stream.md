---
title: "stream"
description: "Streaming infrastructure for LangGraph."
source: "https://reference.langchain.com/python/langgraph/stream"
category: "reference"
tags: [reference, langgraph, stream]
---

# stream

> **Module** in `langgraph`

📖 [View in docs](https://reference.langchain.com/python/langgraph/stream)

Streaming infrastructure for LangGraph.

Compile a graph with `transformers=[...]` and call `graph.stream_events(version="v3")` /
`graph.astream_events(version="v3")` to drive a transformer pipeline that projects the
graph's raw events into ergonomic per-channel streams.

!!! warning "Deprecated v3 streaming API"

    This module is deprecated along with `stream_events(version="v3")` and
    `astream_events(version="v3")`, and will be removed in LangGraph 1.4.0.
    Use `stream()` or `astream()` with `stream_mode` and `version="v2"`
    instead. See the
    [migration guide](../../../migrate/event-streaming.md).

## Properties

- `SubgraphStatus`

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/288f4046d72b2af31b1c5a9b3b8f5ce6a97ed0db/libs/langgraph/langgraph/stream/__init__.py)
