---
title: "Localai integrations"
description: "Integrate with Localai using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/providers/localai"
category: "docs"
tags: [docs, integrations, providers, localai]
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

# Localai integrations

> Integrate with Localai using LangChain Python.

> [LocalAI](https://localai.io/) is the free, Open Source OpenAI alternative.
> `LocalAI` act as a drop-in replacement REST API that’s compatible with OpenAI API
> specifications for local inferencing. It allows you to run LLMs, generate images,
> audio (and not only) locally or on-prem with consumer grade hardware,
> supporting multiple model families and architectures.

> [!NOTE]
>
> `langchain-localai` is a 3rd party integration package for LocalAI. It provides a simple way to use LocalAI services in LangChain.
> The source code is available on [GitHub](https://github.com/mkhludnev/langchain-localai)

## Installation and setup

**pip**

```bash
pip install langchain-localai
```

**uv**

```bash
uv add langchain-localai
```

## Embedding models

See a [usage example](https://localai.io/features/embeddings/index.html).

## Reranker

See a [usage example](../document_transformers/localai_rerank.md).

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/providers/localai.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
