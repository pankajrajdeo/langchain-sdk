---
title: "Managed Agents patterns"
description: "Build agents for common workflows with LangSmith Managed Agents patterns."
source: "https://docs.langchain.com/langsmith/javascript/managed-agents-patterns"
category: "docs"
tags: [docs, langsmith, javascript, managed-agents-patterns]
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

# Managed Agents patterns

> Build agents for common workflows with LangSmith Managed Agents patterns.

Patterns combine LangSmith Managed Agents primitives such as memory, schedules, channels, browsers, and subagents into working agents. Use each guide as a starting point and adapt its instructions and tools to your workflow.

> [!NOTE]
>
> LangSmith Managed Agents is in [beta](../release-stages.md) on [LangSmith Cloud](../cloud.md), [Bring Your Own Cloud (BYOC)](../byoc.md), and [self-hosted LangSmith v0.18 or later](managed-agents-deploy.md#select-a-self-hosted-instance). Use Managed Agents CLI and SDK v0.10 or later for BYOC and v0.11 or later for self-hosted.

![A central agent connected to eight Managed Agents primitives: channels, schedules, memory, tools, connections, sandboxes, subagents, and skills.](https://mintcdn.com/langchain-5e9cc07a/GZ2-k0Jyy-4RHwQC/langsmith/images/managed-agents-patterns-light.png?fit=max\&auto=format\&n=GZ2-k0Jyy-4RHwQC\&q=85\&s=a359cf4133fa366a916f00faf8e85d95)

## Patterns

* [Watch mode](managed-agents-watch-mode.md): Follow Slack threads or channels, stay quiet by default, and manage thread-scoped check-ins.
* [Goals](managed-agents-goal-oriented.md): Track multi-turn outcomes in user memory and enforce follow-through with a recurring heartbeat.
* [Heartbeats](managed-agents-heartbeats.md): Wake up on a regular cadence for each person, check on pending work, and message them only when needed.
* [Dreaming](managed-agents-dreaming.md): Capture notes during conversations and consolidate them into durable user memory overnight.
* [Playbooks](managed-agents-playbooks.md): Turn shared skills into adoptable workflows with per-user preferences and schedules.
* [Swarm](managed-agents-swarm.md): Fan out parallel work with the built-in `general-purpose` async subagent, specialized workers, and conversation forks.

## Full example

For a complete deployment that combines these patterns in one agent, see the [Persistent Agent sample](https://github.com/langchain-samples/Persistent-Agent). It pairs Slack thread watching, memory-backed goals on an hourly heartbeat, overnight dreaming, adoptable playbooks, and background subagents.

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-patterns.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
