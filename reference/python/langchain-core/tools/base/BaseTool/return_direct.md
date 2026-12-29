---
title: "return_direct"
description: "Whether to return the tool's output directly."
source: "https://reference.langchain.com/python/langchain-core/tools/base/BaseTool/return_direct"
category: "reference"
tags: [reference, langchain-core, tools, base, basetool, return_direct]
---

# return_direct

> **Attribute** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/tools/base/BaseTool/return_direct)

Whether to return the tool's output directly.

Setting this to `True` means that after the tool is called, the `AgentExecutor` will
stop looping.

## Signature

```python
return_direct: bool = False
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/a561b67a812d4c5d4fb6fc2a108e7da8d6a1c68e/libs/core/langchain_core/tools/base.py#L496)
