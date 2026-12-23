---
title: "format_skills_locations"
description: "Render the {skills_locations} slot of the system prompt."
source: "https://reference.langchain.com/python/deepagents/middleware/skills/SkillsMiddleware/format_skills_locations"
category: "reference"
tags: [reference, deepagents, middleware, skills, skillsmiddleware, format_skills_locations]
---

# format_skills_locations

> **Method** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/middleware/skills/SkillsMiddleware/format_skills_locations)

Render the `{skills_locations}` slot of the system prompt.

Override to change how skill sources are described, for example to
state once how a skill's `SKILL.md` path is built so that
`format_skills_list` can leave it out of each entry.

## Signature

```python
format_skills_locations(
    self,
) -> str
```

## Returns

`str`

Text for the `{skills_locations}` slot.

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/a24a2dd8022bd6a37ed6aab753b13e1b724b0a66/libs/deepagents/deepagents/middleware/skills.py#L1114)
