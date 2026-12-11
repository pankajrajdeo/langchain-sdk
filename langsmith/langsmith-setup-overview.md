---
title: "LangSmith setup"
description: "How a LangSmith workspace is organized, where LangSmith runs, and who can do what across your organization."
source: "https://docs.langchain.com/langsmith/langsmith-setup-overview"
category: "docs"
tags: [docs, langsmith, langsmith-setup-overview]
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

# LangSmith setup

> How a LangSmith workspace is organized, where LangSmith runs, and who can do what across your organization.

LangSmith is the platform for testing, deploying, monitoring, and improving agents. This tab covers what you set up before and around that work: how a workspace organizes what you build, where LangSmith runs, and who can do what.

Start with [hosting options](platform-setup.md) if you are deciding where LangSmith runs, or with [agents](agent-registry.md#agent) if you are new to how LangSmith organizes a workspace.

## Explore

> [card] [Hosting options](platform-setup.md)
>
> Cloud, Bring Your Own Cloud (BYOC), and Self-hosted, and how to pick the one that matches where your data has to live.

> [card] [Agent Registry](agent-registry.md)
>
> Agents, the environments that hold each agent's traces, how to switch between agents, and how to build an agent in the UI.

> [card] [Account](admin.md)
>
> Create an account, manage API keys, configure profiles, and review pricing and usage.

> [card] [Govern](govern-overview.md)
>
> Organizations and workspaces, users and access control, auditing, and compliance.

## See also

* [Home](../home.md) for building, testing, deploying, and monitoring agents across the agent development lifecycle
* [Release stages](release-stages.md) for what alpha, beta, and generally available mean
* [Pricing plans](https://docs.langchain.com/langsmith/pricing-plans.md) for what each plan includes

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/langsmith-setup-overview.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
