---
title: "Vercel AI Gateway integrations"
description: "Access models from multiple providers through Vercel AI Gateway using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/providers/vercel-ai-gateway"
category: "docs"
tags: [docs, integrations, providers, vercel-ai-gateway]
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

# Vercel AI Gateway integrations

> Access models from multiple providers through Vercel AI Gateway using LangChain Python.

[Vercel AI Gateway](https://vercel.com/docs/ai-gateway) provides a unified OpenAI-compatible endpoint (`https://ai-gateway.vercel.sh/v1`) for models from OpenAI, Anthropic, Google, DeepSeek, and more, with provider fallbacks and spend tracking.

## Chat models

> [card] [Vercel AI Gateway Chat](../chat/vercel-ai-gateway.md)
>
> Access chat models from multiple providers through Vercel AI Gateway.

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/providers/vercel-ai-gateway.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
