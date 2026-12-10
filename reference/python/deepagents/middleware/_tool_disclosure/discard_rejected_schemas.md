---
title: "discard_rejected_schemas"
description: "Withhold each disclosed tool whose schema model's provider rejects, failing the whole request."
source: "https://reference.langchain.com/python/deepagents/middleware/_tool_disclosure/discard_rejected_schemas"
category: "reference"
tags: [reference, deepagents, middleware, tool_disclosure, discard_rejected_schemas]
---

# discard_rejected_schemas

> **Function** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/middleware/_tool_disclosure/discard_rejected_schemas)

Withhold each disclosed tool whose schema `model`'s provider rejects, failing the whole request.

Anthropic rejects a root `oneOf`, `anyOf` or `allOf` in a tool's input schema,
in `tools` and inline alike. `bind_tools` drops such a tool from `tools`
(bar `allOf`), but an inline disclosure never passes through it, and
withholding it on every path keeps the disclosure equal to what the model
was shown.

## Signature

```python
discard_rejected_schemas(
    disclosure: ToolDisclosure,
    model: object,
) -> None
```

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/0fb1814ead47ad7323135a9eee05bfb30b89da1a/libs/deepagents/deepagents/middleware/_tool_disclosure.py#L156)
