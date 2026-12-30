---
title: "Govern"
description: "Administer users, access control, organizational structure, and compliance policies for your LangSmith organization."
source: "https://docs.langchain.com/langsmith/govern-overview"
category: "docs"
tags: [docs, langsmith, govern-overview]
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

# Govern

> Administer users, access control, organizational structure, and compliance policies for your LangSmith organization.

Administer your LangSmith organization: manage users and access control, organize workspaces and applications, and configure policies and compliance.

Governance also extends to what agents do at runtime: [spend and data protection policies](llm-gateway-spend-policies.md) on model calls, [block and approval policies](tool-gateway-policies.md) on tool calls, [sandboxed execution](sandboxes.md) for agent code, and [human approval](add-human-in-the-loop.md) before sensitive actions.

## Explore

> [card] [Organization administration](administration-overview.md)
>
> Organizations, workspaces, applications, billing, and usage.

> [card] [Users & access control](user-management.md)
>
> Manage users, roles (RBAC), attribute-based access (ABAC), and authentication.

> [card] [Agent Auth and identity](agent-auth-overview.md)
>
> Set up agent identities and credentials for cloud and tool access.

> [card] [Auditing & compliance](audit-logs.md)
>
> Audit logs, data storage and privacy, and compliance controls.

## Related

> [card] [Account setup](admin.md)
>
> Create an account, manage API keys, and review pricing tiers.

> [card] [LLM Gateway](llm-gateway.md)
>
> Proxy LLM calls to enforce spend limits, redact sensitive data, and centrally manage provider credentials.

> [card] [Tool Gateway](tool-gateway.md)
>
> Store credentials for MCP servers in LangSmith, and set policies that block tool calls or require approval.

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/govern-overview.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
