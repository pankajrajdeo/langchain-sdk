---
title: "Ollama integrations"
description: "Integrate with Ollama using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/providers/ollama"
category: "docs"
tags: [docs, integrations, providers, ollama]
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

# Ollama integrations

> Integrate with Ollama using LangChain Python.

This page covers all LangChain integrations with [Ollama](https://ollama.com/).

Ollama allows you to run open-source models (like [`gpt-oss`](https://ollama.com/library/gpt-oss)) locally or in the cloud.

For a complete list of supported models and variants, see the [Ollama model library](https://ollama.ai/library).

## Model interfaces

> [card] [ChatOllama](../chat/ollama.md)
>
> Ollama chat models.

> [card] [OllamaEmbeddings](../embeddings/ollama.md)
>
> Ollama embedding models.

## Other

> [card] [OllamaLLM](../llms/ollama.md)
>
> (Legacy) Ollama text completion models.

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/providers/ollama.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
