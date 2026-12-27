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

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/9785dcc2494de7daa4fa4bd70e5cc90749c38fe8/libs/deepagents/deepagents/middleware/_tool_disclosure.py#L180)
