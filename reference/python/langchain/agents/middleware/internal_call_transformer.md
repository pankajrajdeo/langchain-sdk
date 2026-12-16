---
title: "internal_call_transformer"
description: "Tag and filter middleware-internal model calls."
source: "https://reference.langchain.com/python/langchain/agents/middleware/internal_call_transformer"
category: "reference"
tags: [reference, langchain, agents, middleware, internal_call_transformer]
---

# internal_call_transformer

> **Module** in `langchain`

📖 [View in docs](https://reference.langchain.com/python/langchain/agents/middleware/internal_call_transformer)

Tag and filter middleware-internal model calls.

Tag internal calls with `internal_call_metadata()` and declare
`transformers = (InternalCallTransformer,)` on the middleware class to keep
them out of `run.messages`. Both APIs are public for third-party middleware.

!!! warning "Deprecated"
    Both APIs only affect event streaming (`stream_events(version="v3")`). They
    were deprecated in langchain 1.7.0 and will be removed in 1.8.0. To keep a
    model call out of the stream, tag its config with
    `langgraph.constants.TAG_NOSTREAM` instead.

## Properties

- `INTERNAL_CALL_METADATA_KEY`

## Methods

- [`internal_call_metadata()`](https://reference.langchain.com/python/langchain/agents/middleware/internal_call_transformer/internal_call_metadata)

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/10e49245bf80fac129416d3857e21cc03abd7db8/libs/langchain_v1/langchain/agents/middleware/internal_call_transformer.py)
