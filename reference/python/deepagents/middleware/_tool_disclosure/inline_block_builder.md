---
title: "inline_block_builder"
description: "Return how model is given a tool mid-conversation, or None if it can't be."
source: "https://reference.langchain.com/python/deepagents/middleware/_tool_disclosure/inline_block_builder"
category: "reference"
tags: [reference, deepagents, middleware, tool_disclosure, inline_block_builder]
---

# inline_block_builder

> **Function** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/middleware/_tool_disclosure/inline_block_builder)

Return how `model` is given a tool mid-conversation, or `None` if it can't be.

## Signature

```python
inline_block_builder(
    model: object,
) -> Callable[[BaseTool], ToolBlock] | None
```

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/1d7190f4b0456cc6205d535acfeb22d2a47e4d48/libs/deepagents/deepagents/middleware/_tool_disclosure.py#L180)
