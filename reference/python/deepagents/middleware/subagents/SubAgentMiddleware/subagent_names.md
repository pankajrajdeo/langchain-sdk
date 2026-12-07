---
title: "subagent_names"
description: "Declared subagent names. Public so streamers can discover them without introspecting the task tool's closure."
source: "https://reference.langchain.com/python/deepagents/middleware/subagents/SubAgentMiddleware/subagent_names"
category: "reference"
tags: [reference, deepagents, middleware, subagents, subagentmiddleware, subagent_names]
---

# subagent_names

> **Attribute** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/middleware/subagents/SubAgentMiddleware/subagent_names)

Declared subagent names. Public so streamers can discover them
without introspecting the `task` tool's closure.

## Signature

```python
subagent_names: frozenset[str] = frozenset(spec['name'] for spec in subagents)
```

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/1d7190f4b0456cc6205d535acfeb22d2a47e4d48/libs/deepagents/deepagents/middleware/subagents.py#L1119)
