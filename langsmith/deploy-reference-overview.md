---
title: "Reference"
description: "Reference for the LangSmith Agent Server SDKs, CLI, and APIs for deploying and interacting with agents."
source: "https://docs.langchain.com/langsmith/deploy-reference-overview"
category: "docs"
tags: [docs, langsmith, deploy-reference-overview]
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

# Reference

> Reference for the LangSmith Agent Server SDKs, CLI, and APIs for deploying and interacting with agents.

This section is a reference for the SDKs, CLI, and APIs you use to deploy and interact with agents on the [Agent Server](agent-server.md) runtime.

## SDKs and CLI

> [card] [LangSmith Agent Server SDK](https://docs.langchain.com/langsmith/smith-deployments-sdk.md)
>
> Management of LangSmith deployments and revisions using the LangGraph SDK.

> [card] [LangGraph CLI](cli.md)
>
> Build, deploy, and interact with agents from the command line.

> [card] [RemoteGraph](https://docs.langchain.com/langsmith/remote-graph.md)
>
> Client-side interface for calling deployed graphs as if they were local.

## APIs

> [card] [Agent Server API](server-api-ref.md)
>
> REST endpoints exposed by the Agent Server runtime: assistants, threads, runs, cron jobs, and the long-term memory store.

> [card] [Control Plane API](api-ref-control-plane.md)
>
> REST endpoints for managing deployments, revisions, and listeners.

## Releases

> [card] [Agent Server changelog](agent-server-changelog.md)
>
> Version history and release notes for the Agent Server runtime.

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/deploy-reference-overview.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
