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

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/a24a2dd8022bd6a37ed6aab753b13e1b724b0a66/libs/deepagents/deepagents/middleware/skills.py#L1133)
