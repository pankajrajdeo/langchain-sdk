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

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/1d7190f4b0456cc6205d535acfeb22d2a47e4d48/libs/deepagents/deepagents/middleware/_tool_disclosure.py#L203)
