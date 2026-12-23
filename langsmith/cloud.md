---
title: "Cloud (SaaS)"
description: "Get started with LangSmith Cloud, the fully managed hosting option where LangChain runs all LangSmith infrastructure and services."
source: "https://docs.langchain.com/langsmith/cloud"
category: "docs"
tags: [docs, langsmith, cloud]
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

# Cloud (SaaS)

> Get started with LangSmith Cloud, the fully managed hosting option where LangChain runs all LangSmith infrastructure and services.

LangSmith Cloud is the fully managed hosting option for LangSmith. LangChain hosts and operates the [LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-cloud), APIs, and datastores on GCP, AWS, or Azure, depending on your region. LangChain also handles infrastructure, updates, scaling, and maintenance, so there is nothing for you to install or operate.

> [!NOTE]
>
> To keep your data in your own cloud environment instead, see [Bring Your Own Cloud (BYOC)](byoc.md) or [Self-hosted LangSmith](self-hosted.md). To compare all three, see [Hosting options](platform-setup.md).

## Get started

To start using LangSmith Cloud:

**1. Create an account in your region**

[Create an account and API key](create-account-api-key.md). When you sign up, choose the [region](cloud-regions.md#region-urls) where your organization's data must live. You cannot move an organization to another region after sign-up.

**2. Set up your organization**

[Set up workspaces](set-up-hierarchy.md) for your teams, then [invite users and assign roles](user-management.md).

**3. (Optional) Configure network access**

If your firewall restricts traffic, [allowlist the LangSmith Cloud IP addresses](cloud-ip-allowlist.md). Enterprise customers can connect through [private connectivity](cloud-private-connectivity.md) instead of the public internet. To limit inbound access to your organization, request access to the [organization IP allowlist](ip-allowlist.md). To reach private services or route sandbox egress through your network, request beta access to [tunnels](tunnels.md) or [relays](relays.md).

**4. Start building**

Send your first traces with the [observability quickstart](observability-quickstart.md), or run an experiment with the [evaluation quickstart](evaluation-quickstart.md). To run agents on LangSmith Cloud, LangChain also hosts your [Agent Servers](agent-server.md). See [Deploy to Cloud](deploy-to-cloud-overview.md).

## Explore

> [card] [Regions](cloud-regions.md)
>
> Region URLs, and where each region stores trace, authentication, and billing data.

> [card] [Regions FAQ](regions-faq.md)
>
> Compliance, region selection, and pricing questions about regional instances.

> [card] [Architecture](cloud-architecture-and-scalability.md)
>
> The components every region runs, and the GCP, AWS, and Azure services that host them.

> [card] [IP addresses](cloud-ip-allowlist.md)
>
> Static egress and ingress IP addresses to allowlist in your firewall or VPC.

> [card] [Private connectivity](cloud-private-connectivity.md)
>
> Connect through AWS PrivateLink, GCP Private Service Connect, or Azure Private Link. Enterprise only.

> [card] [Tunnels](tunnels.md)
>
> Reach services on your private network from LangSmith Cloud through an outbound-only connector. Available in beta on request.

> [card] [Relays](relays.md)
>
> Route selected sandbox outbound connections through a connector in your network. Available in beta on request.

> [card] [API rate limits](cloud-rate-limits.md)
>
> The request limits each API endpoint enforces in the GCP US and GCP EU regions.

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/cloud.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
