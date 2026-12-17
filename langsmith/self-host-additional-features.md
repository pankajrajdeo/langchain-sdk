---
title: "Configure additional self-hosted features"
description: "Choose which optional self-hosted LangSmith features to install, such as Sandboxes, Engine, Fleet, and Agent Server hosting, and in what order."
source: "https://docs.langchain.com/langsmith/self-host-additional-features"
category: "docs"
tags: [docs, langsmith, self-host-additional-features]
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

# Configure additional self-hosted features

> Choose which optional self-hosted LangSmith features to install, such as Sandboxes, Engine, Fleet, and Agent Server hosting, and in what order.

[Self-hosted LangSmith](self-hosted.md) supports optional features beyond the base installation. Complete the [Kubernetes installation](kubernetes.md) first. It already includes observability and evaluation, plus [Insights and Engine chat](self-host-insights-chat.md). Then follow only the guides your use case requires.

## Choose additional features

Each feature has its own setup guide. Follow only the guides for the features you need. When one feature depends on another, set up the dependency first.

* **[Sandboxes](enable-self-hosted-sandboxes.md)**: Run isolated code workloads. Its guide covers KVM-capable nodes, JuiceFS storage, and optional service URLs.
* **[Engine](engine-self-hosted.md)**: Diagnose recurring issues and propose fixes. Engine requires Sandboxes, a license with the Engine entitlement, a model configuration, and Helm chart version 0.16.0 or later. [Air-gapped installations](engine-self-hosted.md#air-gapped-installations) and your own model providers require Helm chart version 0.17.0 or later.
* **[Fleet](enable-self-hosted-fleet.md)**: Create and manage no-code agents. Its guide covers Fleet services and optional tools and triggers.
* **[LLM Gateway](llm-gateway-self-hosted.md)**: Route model calls and apply policies. It requires Helm chart version 0.17.1 or later. Its guide covers service connectivity, provider configuration, and your first gateway call.
* **[LLM auth proxy](llm-auth-proxy-self-hosted.md)**: Enforce your own authentication rules for model calls without exposing provider credentials to users. Requires a LangSmith Enterprise plan.
* **[Agent Server hosting](enable-self-hosted-agent-server.md)**: Deploy and manage Agent Servers through the LangSmith UI. Its guide covers KEDA, ingress, the control plane, and the data plane.
* **[LangSmith Managed Agents](python/managed-agents-deploy.md#select-a-self-hosted-instance)**: Deploy agents to your own LangSmith instance. Requires LangSmith v0.18 or later and Agent Server hosting.

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/self-host-additional-features.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
