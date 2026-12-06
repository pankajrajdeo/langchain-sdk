---
title: "unwrap_bound"
description: "Return the chat model inside model.bind(...) or model.with_config(...)."
source: "https://reference.langchain.com/python/deepagents/middleware/_tool_disclosure/unwrap_bound"
category: "reference"
tags: [reference, deepagents, middleware, tool_disclosure, unwrap_bound]
---

# unwrap_bound

> **Function** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/middleware/_tool_disclosure/unwrap_bound)

Return the chat model inside `model.bind(...)` or `model.with_config(...)`.

Chained calls merge into one `RunnableBinding`, so one unwrap is enough.

## Signature

```python
unwrap_bound(
    model: object,
) -> object
```

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/3b2b2452897bbf30d8907e24dbd1315fce00b245/libs/deepagents/deepagents/middleware/_tool_disclosure.py#L203)
