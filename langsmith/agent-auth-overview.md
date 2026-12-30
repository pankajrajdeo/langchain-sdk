---
title: "Agent Auth and identity"
description: "Find the right identity and credential setup for agents running in LangSmith."
source: "https://docs.langchain.com/langsmith/agent-auth-overview"
category: "docs"
tags: [docs, langsmith, agent-auth-overview]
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

# Agent Auth and identity

> Find the right identity and credential setup for agents running in LangSmith.

Agent identity tells LangSmith which [agent environment](agent-environments.md) is making a request. Agent Auth issues tokens that identify agents and stores credentials agents and tools use to connect to other services.

## Choose an authentication setup

| What you want to do | Where to start |
| - | - |
| Let a deployed agent call your cloud as itself, without storing cloud keys | [Configure outbound workload identity for an agent](agent-workload-identity.md) |
| Verify an agent access token issued by LangSmith | [Verify agent access tokens](agent-access-tokens.md) |
| Use a workspace identity rather than an agent identity, such as for an export destination | [Configure workspace outbound identities](outbound-identities.md) |
| Connect an external account for an agent to use through Tool Gateway | [Connect accounts to Tool Gateway](tool-gateway-connect-accounts.md#connect-an-account-for-an-agent) |

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/agent-auth-overview.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
