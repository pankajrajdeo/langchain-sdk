---
title: "Set up LangSmith"
description: "Host and manage LangSmith infrastructure for observability, evaluation, and prompt engineering."
source: "https://docs.langchain.com/langsmith/platform-setup"
category: "docs"
tags: [docs, langsmith, platform-setup]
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

# Set up LangSmith

> Host and manage LangSmith infrastructure for observability, evaluation, and prompt engineering.

Set up **LangSmith** for [observability](observability.md), [evaluation](evaluation.md), and [prompt engineering](prompt-context-hub.md#prompts). LangSmith offers Cloud, Bring Your Own Cloud (BYOC), and Self-hosted options. Choose the option that matches where your data has to live and who runs the infrastructure.

> [!NOTE]
>
> If you also want to deploy agents in production, you can use [**LangSmith Agent Server**](agent-server.md) with Cloud, BYOC, or Self-hosted.

> [card] [Cloud](cloud.md)
>
> Fully managed observability, evaluation, and prompt engineering.

> [card] [BYOC](byoc.md)
>
> Full control over your data, while LangChain manages the infrastructure.

> [card] [Self-hosted](self-hosted.md)
>
> Full control with observability, evaluation, and prompt engineering in your infrastructure.

Self-hosted and BYOC are available on the [Enterprise plan](https://docs.langchain.com/langsmith/pricing-plans.md). [Get a demo](https://www.langchain.com/contact-sales) to learn more.

## Compare Cloud, BYOC, and Self-hosted

| Feature | **Cloud** | **BYOC** | **Self-hosted** |
| - | - | - | - |
| **Who runs the infrastructure** | LangChain | LangChain runs the control plane, you run your data planes | You |
| **Where sensitive data lives** | LangChain's cloud | Your VPC | Your VPC |
| **Upgrades and patches** | Automatic | Automatic | Manual |
| **Scaling** | Automatic | Automatic, managed by LangChain | Manual |

[LangSmith Managed Agents](python/managed-agents-overview.md) is available in [beta](release-stages.md) on Cloud, BYOC, and [self-hosted LangSmith v0.18 or later](python/managed-agents-deploy.md#select-a-self-hosted-instance). Use Managed Agents CLI and SDK v0.10 or later for BYOC and v0.11 or later for self-hosted.

Cloud, BYOC, and Self-hosted support [LangSmith Agent Server](agent-server.md) for agent workloads. Refer to [Deploy agents](deploy-overview.md) to pick a topology (Cloud managed, BYOC, Hybrid, self-hosted with control plane, or standalone).

## Common setups

* **Fastest to start, managed everything.** [LangSmith Cloud](cloud.md) paired with [LangSmith Agent Server](agent-server.md) on Cloud. LangChain hosts the platform, and, when you use LangSmith Agent Server, also hosts your Agent Servers.
* **Bring Your Own Cloud.** Data stays in your VPC, and LangChain manages the infrastructure. Refer to the [BYOC overview](byoc.md).
* **Observability data must stay in your infrastructure.** Self-hosted LangSmith, paired with any Agent Server hosting topology, including [self-hosted Agent Server hosting](deploy-with-control-plane.md) for agent workloads.
* **Managed observability, agents in your VPC.** LangSmith Cloud paired with [Hybrid](hybrid.md) LangSmith Agent Server. Traces and evaluations stay on SaaS while agent workloads stay in your infrastructure.
* **Observability only, no agent hosting.** LangSmith Cloud or self-hosted, without Agent Server hosting. Run your agents wherever you already run apps and send traces to LangSmith.

## Related

> [card] [Account setup](admin.md)
>
> Create an account, manage API keys, and choose a pricing tier.

> [card] [Plans and pricing](https://www.langchain.com/pricing)
>
> Compare LangSmith plans and tiers.

> [card] [Observability](observability.md)
>
> Trace and monitor your LLM applications.

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/platform-setup.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
