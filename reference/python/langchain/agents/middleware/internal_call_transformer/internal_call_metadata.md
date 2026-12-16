---
title: "internal_call_metadata"
description: "Return metadata that marks a model call as internal to middleware."
source: "https://reference.langchain.com/python/langchain/agents/middleware/internal_call_transformer/internal_call_metadata"
category: "reference"
tags: [reference, langchain, agents, middleware, internal_call_transformer, internal_call_metadata]
---

# internal_call_metadata

> **Function** in `langchain`

📖 [View in docs](https://reference.langchain.com/python/langchain/agents/middleware/internal_call_transformer/internal_call_metadata)

Return metadata that marks a model call as internal to middleware.

!!! warning "Deprecated"
    Deprecated since langchain 1.7.0 and will be removed in 1.8.0. Tag the
    model call's config with `langgraph.constants.TAG_NOSTREAM` instead.

## Signature

```python
internal_call_metadata() -> dict[str, Any]
```

## Returns

`dict[str, Any]`

A mapping to merge into a model call's `config["metadata"]`.

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/10e49245bf80fac129416d3857e21cc03abd7db8/libs/langchain_v1/langchain/agents/middleware/internal_call_transformer.py#L53)
