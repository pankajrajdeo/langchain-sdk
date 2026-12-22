---
title: "transformers"
description: "Stream transformer factories registered by the middleware."
source: "https://reference.langchain.com/python/langchain/agents/middleware/types/AgentMiddleware/transformers"
category: "reference"
tags: [reference, langchain, agents, middleware, types, agentmiddleware, transformers]
---

# transformers

> **Attribute** in `langchain`

📖 [View in docs](https://reference.langchain.com/python/langchain/agents/middleware/types/AgentMiddleware/transformers)

Stream transformer factories registered by the middleware.

Each entry is a scope-aware factory invoked as `factory(scope)` so every
invocation receives a fresh instance. Factories are merged with the
`transformers` argument of [`create_agent`][langchain.agents.create_agent]
at graph compile time, after the `ToolCallTransformer` and before any
user-supplied entries.

!!! warning "Deprecated"
    Deprecated since langchain 1.7.0 and will be removed in 2.0.0. Stream
    transformers only apply to event streaming (`stream_events(version="v3")`),
    which is deprecated. To stream custom data, write it with
    `get_stream_writer()` and read it with `stream_mode="custom"`.

## Signature

```python
transformers: Sequence[TransformerFactory] = ()
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/1203fe148d1cfbb3d2d1b98a3b3ea273ca22e17e/libs/langchain_v1/langchain/agents/middleware/types.py#L415)
