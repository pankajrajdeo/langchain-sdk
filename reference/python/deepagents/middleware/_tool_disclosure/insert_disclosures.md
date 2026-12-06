---
title: "insert_disclosures"
description: "Insert one SystemMessage per insertion point, carrying the tools anchored there."
source: "https://reference.langchain.com/python/deepagents/middleware/_tool_disclosure/insert_disclosures"
category: "reference"
tags: [reference, deepagents, middleware, tool_disclosure, insert_disclosures]
---

# insert_disclosures

> **Function** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/middleware/_tool_disclosure/insert_disclosures)

Insert one `SystemMessage` per insertion point, carrying the tools anchored there.

Each message lands at the same index with the same bytes on every call while
its anchor stays visible, so the provider's cached prefix survives.

## Signature

```python
insert_disclosures(
    messages: Sequence[AnyMessage],
    disclosure: ToolDisclosure,
    build: Callable[[BaseTool], ToolBlock],
) -> list[AnyMessage]
```

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/3b2b2452897bbf30d8907e24dbd1315fce00b245/libs/deepagents/deepagents/middleware/_tool_disclosure.py#L121)
