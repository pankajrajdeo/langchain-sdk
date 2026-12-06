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

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/3b2b2452897bbf30d8907e24dbd1315fce00b245/libs/deepagents/deepagents/middleware/_tool_disclosure.py#L143)
