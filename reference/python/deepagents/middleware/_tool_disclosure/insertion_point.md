---
title: "insertion_point"
description: "Index after the anchor's tool-result batch and any follow-ups queued behind it."
source: "https://reference.langchain.com/python/deepagents/middleware/_tool_disclosure/insertion_point"
category: "reference"
tags: [reference, deepagents, middleware, tool_disclosure, insertion_point]
---

# insertion_point

> **Function** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/middleware/_tool_disclosure/insertion_point)

Index after the anchor's tool-result batch and any follow-ups queued behind it.

Anthropic needs the disclosure after a user turn and before an assistant turn,
so it may not split a tool-result batch or sit in front of a user message;
OpenAI needs it to keep its position. An empty reply is skipped too: Anthropic
drops it, leaving no assistant turn there.

## Signature

```python
insertion_point(
    messages: Sequence[AnyMessage],
    anchor: int,
) -> int
```

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/f1137c03442eee73c72fe66687eabc786e880653/libs/deepagents/deepagents/middleware/_tool_disclosure.py#L104)
