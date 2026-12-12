---
title: "Deploy agents"
description: "Deploy agents to production on LangSmith Agent Server, on LangSmith Cloud, BYOC, your own infrastructure, or a standalone server."
source: "https://docs.langchain.com/langgraph-platform"
category: "docs"
tags: [docs, langgraph-platform]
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

# Deploy agents

> Deploy agents to production on LangSmith Agent Server, on LangSmith Cloud, BYOC, your own infrastructure, or a standalone server.

Deploy your agents to production on [LangSmith Agent Server](langsmith/agent-server.md), the runtime for agent workloads, with durable execution, real-time streaming, and horizontal scaling. Agent Server hosting provides the infrastructure and deployment management around it. Deploy to Cloud, BYOC, or your own infrastructure, or run a standalone Agent Server without a control plane.

> [!TIP]
>
> This page covers where your agents run. Where you run LangSmith itself (for observability, evaluation, and prompt engineering) is a separate choice. For more information, see [Platform setup](langsmith/platform-setup.md).

## Choose your agent framework

Agent Server is framework-agnostic. You can deploy agents built with:

> [card] [LangGraph (and LangChain)](langsmith/deployment-quickstart.md)
>
> Use the LangGraph CLI and app templates to deploy an application to LangSmith.

> [card] [Google ADK](langsmith/deploy-google-adk.md)
>
> Deploy Google Agent Development Kit (ADK) agent as a LangGraph with the `deployments-wrap-sdk` package.

> [card] [Other frameworks](langsmith/deploy-other-frameworks.md)
>
> Deploy Claude Agent SDK, Strands, CrewAI, AutoGen, and other agent frameworks with the Functional API or `deployments-wrap-sdk`.

> [card] [Looking to deploy Deep Agents?](langsmith/python/managed-agents-overview.md)
>
> Use LangSmith Managed Agents: the managed runtime for deploying code-first Deep Agents.

## Choose a hosting environment

Pick an environment based on where you want the [control plane](langsmith/control-plane.md) and [data plane](langsmith/data-plane.md) (Agent Servers and their databases) to run. All infrastructure types use the same [Agent Server](langsmith/agent-server.md) runtime.

> [card] [Cloud](langsmith/deploy-to-cloud-overview.md)
>
> Fully managed by LangChain on AWS, Azure, and GCP. Create deployments from GitHub in the LangSmith UI or with [`langgraph deploy`](langsmith/cli.md#deploy). Requires a [Plus plan or above](https://www.langchain.com/pricing).

> [card] [Self-hosted with control plane](langsmith/deploy-with-control-plane.md)
>
> Run the LangSmith Agent Server control plane and Agent Servers in your own Kubernetes cluster, alongside self-hosted LangSmith. Requires the [Enterprise plan](https://www.langchain.com/pricing) with Agent Server hosting enabled.

> [card] [Hybrid](langsmith/hybrid.md)
>
> LangChain-managed control plane with Agent Servers and their data plane in your infrastructure. Traces flow to LangSmith Cloud or self-hosted LangSmith.

> [card] [Standalone server](langsmith/deploy-standalone-server.md)
>
> Deploy Agent Server with Docker, Compose, or Kubernetes. Bring your own PostgreSQL, Redis, and LangSmith license; no control plane. Optional [LangSmith tracing](langsmith/observability.md) to Cloud or a self-hosted instance.

## Common setups

* **Managed hosting for your agents.** LangSmith Agent Server on [Cloud](langsmith/deploy-to-cloud-overview.md). LangChain hosts the control plane, data plane, and databases. Pairs with LangSmith Cloud.
* **Agents in your VPC, control plane managed.** LangSmith Agent Server via [Hybrid](langsmith/hybrid.md). LangChain hosts the control plane; you host Agent Servers and their data plane. Pairs with LangSmith Cloud or self-hosted LangSmith.
* **Full data residency or air-gapped.** [Self-hosted Agent Server hosting](langsmith/deploy-with-control-plane.md). You host the control plane and Agent Servers in your own infrastructure alongside self-hosted LangSmith.
* **Agent runtime only, no control plane.** [Standalone Agent Server](langsmith/deploy-standalone-server.md). Run Agent Server containers with Docker or Kubernetes without a control plane, optionally sending traces to LangSmith Cloud or self-hosted.

## Understand pricing

Agent Servers on LangSmith Cloud are billed on the compute and database resources that each Agent Server requests.

> [!NOTE]
>
> Agent Server hosting on LangSmith Cloud requires a Plus or Enterprise plan. For more information, see the [pricing page](https://www.langchain.com/pricing).

> [card] [LangSmith Agent Server billing](langsmith/billing.md#langsmith-deployment-billing)
>
> See the rates, the hourly cost of each deployment size, and ways to reduce deployment costs.

## After you deploy

Deployed agents use the Agent Server execution model: **assistants** for configuration, **threads** for state, and **runs** for workloads. For capabilities, auth, server customization, and tutorials, see [Agent Server](langsmith/agent-server.md).

> [card] [Update prompts and contexts without redeploying](langsmith/prompt-context-hub.md)
>
> Manage the prompts and versioned contexts your deployed agents pull at runtime, so you can change behavior without a full deploy.

> [card] [Interact with your deployment using RemoteGraph](langsmith/use-remote-graph.md)
>
> Call your deployed graph from client code as if it were a local compiled graph.

> [card] [Find and fix failures with Engine](langsmith/engine.md)
>
> Once agents are in production, use LangSmith Engine to detect recurring failures in their traces, diagnose root causes, and resolve them.

## Full-stack web apps

Ship a LangChain.js agent with a chat UI. The Vite example runs the agent on LangSmith Agent Server, behind a separate Vite + React UI.

> [card] [Full-stack web apps](langsmith/deploy-vite-langsmith.md)
>
> Ship a LangChain.js chat app: pair LangSmith Agent Server with a Vite + React UI.

***

[Connect these docs](use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/deploy-overview.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
