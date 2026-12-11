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

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/fcd20d61f2fee5c66257378e66e52e8aac9a3de8/libs/deepagents/deepagents/middleware/skills.py#L316)
