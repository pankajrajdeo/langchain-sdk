---
title: "compatibility"
description: "Environment requirements."
source: "https://reference.langchain.com/python/deepagents/middleware/skills/SkillMetadata/compatibility"
category: "reference"
tags: [reference, deepagents, middleware, skills, skillmetadata, compatibility]
---

# compatibility

> **Attribute** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/middleware/skills/SkillMetadata/compatibility)

Environment requirements.

Constraints per Agent Skills specification:

- 1-500 characters if provided
- Should only be included if there are specific compatibility requirements
- Can indicate intended product, required packages, etc.

## Signature

```python
compatibility: str | None
```

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/1d7190f4b0456cc6205d535acfeb22d2a47e4d48/libs/deepagents/deepagents/middleware/skills.py#L316)
