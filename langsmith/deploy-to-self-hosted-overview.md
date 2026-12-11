---
title: "Deploy to self-hosted"
description: "Host LangSmith Agent Server on your own infrastructure with full control over data, networking, and resources."
source: "https://docs.langchain.com/langsmith/deploy-to-self-hosted-overview"
category: "docs"
tags: [docs, langsmith, deploy-to-self-hosted-overview]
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

# Deploy to self-hosted

> Host LangSmith Agent Server on your own infrastructure with full control over data, networking, and resources.

Self-hosted Agent Server hosting runs [LangSmith Agent Server](agent-server.md) and its supporting databases inside infrastructure that you operate. With a full self-hosted LangSmith installation, you also run the control plane and data plane listener.

LangChain ships the container images, Helm charts, and license; you provide the Kubernetes cluster (or Docker host), PostgreSQL, Redis, and the networking and observability tooling that fit your environment. Self-hosted is the best deployment option when you have data residency, regulatory constraints, custom networking, or air-gapped requirements.

Self-hosted deployments require an [Enterprise plan](https://www.langchain.com/pricing) and the LangSmith license key delivered with that plan. For a setup guide, see [Self-hosted LangSmith](self-hosted.md).

## Topologies

LangSmith supports three self-hosted topologies that trade off setup complexity against control-plane features. Reference pages for [platform features](self-hosted-platform-features.md), [Agent Server metrics](self-hosted-agent-server-metrics.md), and [diagnostics](diagnostics-self-hosted.md) apply to all three.

> [card] [Full self-hosted platform](deploy-with-control-plane.md)
>
> The complete LangSmith platform—[control plane](control-plane.md) UI and APIs, [data plane](data-plane.md) listener, observability, evaluation, and agent deployment management. Best for teams that want the LangSmith product experience inside their own network.

> [card] [Hybrid](hybrid.md)
>
> LangChain-hosted control plane with the data plane (Agent Servers and databases) in your infrastructure. Best when you want managed deployment workflows but need agent workloads and customer data to stay inside your VPC.

> [card] [Standalone server](deploy-standalone-server.md)
>
> The lightest option—Agent Server containers (API + queue workers) with your own PostgreSQL and Redis. No control plane, no managed UI. Best for embedding the runtime into existing infrastructure or running air-gapped.

> [card] [Platform features](self-hosted-platform-features.md)
>
> Reference for self-hosted-only platform behavior: custom Postgres and Redis, listeners, and resource customization.

> [card] [Agent Server metrics](self-hosted-agent-server-metrics.md)
>
> Prometheus and Datadog export for Agent Server, including Agent Server UI metrics and internal metrics.

> [card] [Diagnostics](diagnostics-self-hosted.md)
>
> Collect logs, inspect state, and troubleshoot a self-hosted installation.

## Who manages what

Self-hosted shifts ownership of infrastructure operations from LangChain to your team, which provides flexibility and control over how you configure and operate is layer:

| | **Who manages it** | **Where it runs** |
| - | - | - |
| LangSmith platform (UI, APIs, datastores) | You | Your infrastructure |
| Agent Server runtime | You | Your infrastructure |
| PostgreSQL and Redis | You | Your infrastructure |
| CI/CD for your apps | You | Your CI environment |
| Upgrades, scaling, and backups | You | Your infrastructure |

In return, you can integrate with your own [Postgres](self-hosted-platform-features.md#custom-postgresql) and [Redis](self-hosted-platform-features.md#custom-redis), size [CPU and memory](self-hosted-platform-features.md#resource-customization) for your workload, and operate inside your existing network and observability stack. For the corresponding Cloud-managed model, see [Deploy to Cloud](deploy-to-cloud-overview.md).

## Next steps

> [card] [Pick a topology](deploy-standalone-server.md)
>
> Compare standalone server, full platform, and hybrid to find the right fit.

> [card] [Enable Agent Server hosting](enable-self-hosted-agent-server.md)
>
> Add a control plane and data plane to deploy and manage agents on self-hosted LangSmith.

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/deploy-to-self-hosted-overview.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
