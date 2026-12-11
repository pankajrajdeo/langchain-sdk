---
title: "Deploy to BYOC"
description: "Deploy a LangSmith Agent Server to a Bring Your Own Cloud data plane."
source: "https://docs.langchain.com/langsmith/deploy-to-byoc"
category: "docs"
tags: [docs, langsmith, deploy-to-byoc]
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

# Deploy to BYOC

> Deploy a LangSmith Agent Server to a Bring Your Own Cloud data plane.

[Bring Your Own Cloud (BYOC)](byoc.md) runs LangSmith Agent Servers in your cloud environment. LangChain operates the data plane, so you can deploy agents without managing the underlying infrastructure. For details, see the [shared responsibility model](byoc-shared-responsibility.md).

## Before you deploy

You need an active data plane and a LangSmith workspace on that data plane. If you do not have a data plane, follow the onboarding guide for [AWS](byoc-onboarding-aws.md), [Azure](byoc-onboarding-azure.md), or [Google Cloud](byoc-onboarding-gcp.md).

Data planes use a private endpoint by default. Before opening the workspace, [connect to the data plane's network](byoc-usage.md#find-your-data-plane-endpoint), and in Chrome or Edge, [allow local network access](byoc-usage.md#allow-local-network-access-in-chrome-and-edge).

## Create an Agent Server

In LangSmith, switch to the workspace on your BYOC data plane and start a new deployment from **Agent Servers**. Choose a source:

* **Docker image**: Use [`langgraph build`](cli.md#build) to package your application. Push the image to a registry your data plane can access, then enter its path in **Image Path**.
* **GitHub repository**: [Enable GitHub builds](byoc-deploy-from-github.md) to build from source in your data plane.

To enable GitHub builds, scale to zero, dedicated deployments, monitoring, custom namespaces, or per-deployment identities, see [Optional BYOC features](byoc-optional-features.md).

## Use your deployment

Use the [BYOC usage guide](byoc-usage.md) to find your data plane endpoint and configure your application to send traces and API requests to it.

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/deploy-to-byoc.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
