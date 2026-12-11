---
title: "Add skills to Managed Agents"
description: "Add reusable task-specific instructions to a managed agent."
source: "https://docs.langchain.com/langsmith/javascript/managed-agents-skills"
category: "docs"
tags: [docs, langsmith, javascript, managed-agents-skills]
---

---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://docs.langchain.com/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.langchain.com/llms.txt
> Use this file to discover all available pages before exploring further.

# Add skills to Managed Agents

> Add reusable task-specific instructions to a managed agent.

Skills package task-specific procedures and supporting files into reusable directories. LangSmith Managed Agents discovers them automatically. The agent loads a skill's full contents only when the task matches the description in the frontmatter.

> [!NOTE]
>
> LangSmith Managed Agents is in [beta](../release-stages.md) on [LangSmith Cloud](../cloud.md), [Bring Your Own Cloud (BYOC)](../byoc.md), and [self-hosted LangSmith v0.18 or later](managed-agents-deploy.md#select-a-self-hosted-instance). Use Managed Agents CLI and SDK v0.10 or later for BYOC and v0.11 or later for self-hosted.

Put each skill under `skills/` at the project root:

```text
my-agent/
  agent.ts
  skills/
    research/
      SKILL.md
```

For the full project layout, see [Project structure](managed-agents-project-structure.md).

## Add a skill

Use skills for procedures the agent should follow only when a task matches the description in the frontmatter:

**1. Create a skill directory**

Each skill directory needs a `SKILL.md` file with `name` and `description` frontmatter:

**skills/research/SKILL.md**

```markdown
---
name: research
description: Gather and synthesize context before answering complex questions.
---

# Research

Use this skill when a task needs more than a direct answer.

1. Identify what information is missing.
2. Use `query_db` to look up relevant records.
3. Summarize findings before responding to the user.
```

For skill authoring patterns and the complete format, see [Skills](../../javascript/deepagents/skills.md).

To understand progressive disclosure, see [How the agent uses skills](#how-the-agent-uses-skills).

**2. Add supporting files (Optional)**

A skill directory can also contain supporting scripts, reference files, and templates. Reference these files from `SKILL.md` so the agent knows when to use them:

```text
skills/
  research/
    SKILL.md
    templates/
      report.md
    scripts/
      fetch_sources.ts
```

## How the agent uses skills

At startup, the agent sees each skill's `name` and `description`. When a task matches a skill's description, the agent reads the full `SKILL.md` and follows its instructions. Supporting files are loaded only when needed.

The agent cannot modify skills at runtime.

## Deployment

When you run `mda deploy`, LangSmith Managed Agents syncs every UTF-8 file under `skills/` to the agent's [Context Hub](managed-agents-context-hub.md).

You can then edit skills in the LangSmith UI and apply those changes to the agent.

It is best to keep the skill files in the repo as the source of truth for lasting changes, as later deployments sync the project copies again and remove deployed skill files that do not exist locally.

For what syncs, what does not, and how to open the repo from a deployment, see [Context Hub](managed-agents-context-hub.md).

## When to use skills

| Concept | Role | Loaded when |
| - | - | - |
| **[Instructions](managed-agents-instructions.md)** | Always-on system prompt | Every run |
| **Skills** | Task-specific procedures | When the agent selects them |
| **[Memory](managed-agents-memory.md)** | Knowledge the agent can update | When durable memory is enabled |

For more information, see [Project structure](managed-agents-project-structure.md). For complete projects that ship many skills, see the [design agent](managed-agents-design-agent.md) and [persistent agent](https://github.com/langchain-samples/Persistent-Agent) templates.

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-skills.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
