---
title: "Add instructions to Managed Agents"
description: "Define the system prompt for a managed agent in instructions.md."
source: "https://docs.langchain.com/langsmith/javascript/managed-agents-instructions"
category: "docs"
tags: [docs, langsmith, javascript, managed-agents-instructions]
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

# Add instructions to Managed Agents

> Define the system prompt for a managed agent in instructions.md.

Instructions define always-on agent behavior. They form the core of the agent's system prompt.

> [!NOTE]
>
> LangSmith Managed Agents is in [beta](../release-stages.md) on [LangSmith Cloud](../cloud.md), [Bring Your Own Cloud (BYOC)](../byoc.md), and [self-hosted LangSmith v0.18 or later](managed-agents-deploy.md#select-a-self-hosted-instance). Use Managed Agents CLI and SDK v0.10 or later for BYOC and v0.11 or later for self-hosted.

Put the instructions for your agent into `instructions.md` at the project root:

```text
my-agent/
  instructions.md
```

For the full project layout, see [Project structure](managed-agents-project-structure.md).

## Add instructions

Create or modify `instructions.md` to define the agent's role, behavior, constraints, and guidance for using its tools:

**instructions.md**

```markdown
# Assistant

You are a helpful assistant.
```

LangSmith Managed Agents inserts instructions into the agent's system prompt on every run.
The agent cannot modify these instructions at runtime.

## Deployment

When you run `mda deploy`, LangSmith Managed Agents syncs `instructions.md` to the agent's [Context Hub](managed-agents-context-hub.md).

You can then edit the instructions in the LangSmith UI and have those changes apply to the agent.

It is best to keep the `instructions.md` file in the repo as the source of truth for lasting changes, as later deployments sync the project copy again.

For what syncs, what does not, and how to open the repo from a deployment, see [Context Hub](managed-agents-context-hub.md).

## When to use instructions

| Concept | Role | Loaded when |
| - | - | - |
| **Instructions** | Always-on system prompt | Every run |
| **[Skills](managed-agents-skills.md)** | Task-specific procedures | When the agent selects them |
| **[Memory](managed-agents-memory.md)** | Knowledge the agent can update | When durable memory is enabled |

For more information, see [Project structure](managed-agents-project-structure.md).

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-instructions.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
