---
title: "format_skills_list"
description: "Render the {skills_list} slot of the system prompt."
source: "https://reference.langchain.com/python/deepagents/middleware/skills/SkillsMiddleware/format_skills_list"
category: "reference"
tags: [reference, deepagents, middleware, skills, skillsmiddleware, format_skills_list]
---

# format_skills_list

> **Method** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/middleware/skills/SkillsMiddleware/format_skills_list)

Render the `{skills_list}` slot of the system prompt.

Override to change how skills are listed, for example to group them
by source or shorten their descriptions. Each skill's full
instructions are at `skill["path"]`.

## Signature

```python
format_skills_list(
    self,
    skills: list[SkillMetadata],
) -> str
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `skills` | `list[SkillMetadata]` | Yes | Skills to list, after later sources have overridden earlier ones. May be empty. |

## Returns

`str`

Text for the `{skills_list}` slot.

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/fcd20d61f2fee5c66257378e66e52e8aac9a3de8/libs/deepagents/deepagents/middleware/skills.py#L1104)
