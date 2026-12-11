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

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/fcd20d61f2fee5c66257378e66e52e8aac9a3de8/libs/deepagents/deepagents/middleware/_tool_disclosure.py#L180)
