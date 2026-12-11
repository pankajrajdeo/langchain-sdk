---
title: "Baseten integrations"
description: "Integrate with Baseten using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/providers/baseten"
category: "docs"
tags: [docs, integrations, providers, baseten]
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

# Baseten integrations

> Integrate with Baseten using LangChain Python.

This page covers all LangChain integrations with [Baseten](https://baseten.co).

Baseten provides infrastructure for deploying and serving ML models. Access open source models via [model APIs](https://docs.baseten.co/development/model-apis/overview#supported-models) or run proprietary and fine-tuned models on dedicated GPUs through dedicated deployments.

## Model interfaces

> [card] [ChatBaseten](../chat/baseten.md)
>
> Baseten chat models.

> [card] [BasetenEmbeddings](../embeddings/baseten.md)
>
> Baseten embedding models.

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/providers/baseten.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
