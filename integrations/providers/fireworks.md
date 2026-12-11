---
title: "Fireworks integrations"
description: "Integrate with Fireworks AI using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/providers/fireworks"
category: "docs"
tags: [docs, integrations, providers, fireworks]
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

# Fireworks integrations

> Integrate with Fireworks AI using LangChain Python.

[Fireworks AI](https://fireworks.ai/) hosts open and proprietary language models with fast inference. The `langchain-fireworks` package implements LangChain chat and embedding interfaces for the Fireworks API.

## Installation and setup

**pip**

```bash
pip install langchain-fireworks
```

**uv**

```bash
uv add langchain-fireworks
```

Get an API key from [fireworks.ai](https://app.fireworks.ai/login) and set the `FIREWORKS_API_KEY` environment variable.

## Model interfaces

> [card] [ChatFireworks](../chat/fireworks.md)
>
> Interface to chat models hosted on Fireworks AI.

> [card] [FireworksEmbeddings](../embeddings/fireworks.md)
>
> Embedding models served by Fireworks AI.

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/providers/fireworks.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
