---
title: "Persistent Agent template"
description: "An open-source, always-on, goal-oriented agent built on LangSmith Managed Agents with memory, browser use, playbooks, and background subagents."
source: "https://docs.langchain.com/langsmith/javascript/managed-agents-persistent-agent"
category: "docs"
tags: [docs, langsmith, javascript, managed-agents-persistent-agent]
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

# Persistent Agent template

> An open-source, always-on, goal-oriented agent built on LangSmith Managed Agents with memory, browser use, playbooks, and background subagents.

The [Persistent Agent](https://github.com/langchain-samples/Persistent-Agent) is an open-source, always-on agent built on LangSmith Managed Agents. It is proactive and goal-oriented: it tracks goals in memory, checks in on an hourly heartbeat, and runs work in the background so your team stays unblocked.

> [!NOTE]
>
> LangSmith Managed Agents is in [beta](../release-stages.md) on [LangSmith Cloud](../cloud.md), [Bring Your Own Cloud (BYOC)](../byoc.md), and [self-hosted LangSmith v0.18 or later](managed-agents-deploy.md#select-a-self-hosted-instance). Use Managed Agents CLI and SDK v0.10 or later for BYOC and v0.11 or later for self-hosted.

## What it does

* **Memory-backed goals**: The agent stores goals in [memory](managed-agents-memory.md) and reviews them on every heartbeat. Tell it what matters, and it tracks progress over time.
* **Hourly heartbeat**: A [schedule](managed-agents-schedules.md) wakes the agent every hour to advance goals and, rarely, offer a [playbook](managed-agents-playbooks.md) in Slack.
* **Overnight dreaming**: An overnight [schedule](managed-agents-dreaming.md) lets the agent reflect and reorganize memory without blocking a user thread.
* **Adoptable playbooks**: Users can adopt shared [playbooks](managed-agents-playbooks.md) and run recurring tasks on their own schedule with their own preferences.
* **Background subagents**: Long tasks run in [async subagents](managed-agents-subagents.md) so the main agent stays responsive in Slack.
* **Slack thread watching**: The agent [watches threads](managed-agents-watch-mode.md) it is active in and responds when a reply arrives.
* **Browser use and tools**: A per-person [browser](managed-agents-browser-use.md) keeps logins across conversations, and a [Tool Gateway](../tool-gateway.md) kit supplies connected apps.

For deploy instructions and configuration, see the [repository README](https://github.com/langchain-samples/Persistent-Agent).

## See also

* [Persistent Agent repository](https://github.com/langchain-samples/Persistent-Agent)
* [Design agent template](managed-agents-design-agent.md)
* [Patterns](managed-agents-patterns.md)
* [Deploy a Managed Agents project](managed-agents-deploy.md)

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-persistent-agent.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
