---
title: "bind_disclosures"
description: "Return request_tools with deferred disclosures undeferred and added ones appended."
source: "https://reference.langchain.com/python/deepagents/middleware/_tool_disclosure/bind_disclosures"
category: "reference"
tags: [reference, deepagents, middleware, tool_disclosure, bind_disclosures]
---

# bind_disclosures

> **Function** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/middleware/_tool_disclosure/bind_disclosures)

Return `request_tools` with deferred disclosures undeferred and added ones appended.

## Signature

```python
bind_disclosures(
    request_tools: Sequence[BaseTool | dict[str, Any]],
    disclosure: ToolDisclosure,
) -> list[BaseTool | dict[str, Any]]
```

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/0fb1814ead47ad7323135a9eee05bfb30b89da1a/libs/deepagents/deepagents/middleware/_tool_disclosure.py#L143)
