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

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/1d7190f4b0456cc6205d535acfeb22d2a47e4d48/libs/deepagents/deepagents/middleware/_tool_disclosure.py#L121)
