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

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/fcd20d61f2fee5c66257378e66e52e8aac9a3de8/libs/deepagents/deepagents/middleware/_tool_disclosure.py#L203)
