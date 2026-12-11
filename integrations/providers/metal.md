---
title: "Metal integrations"
description: "Integrate with Metal using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/providers/metal"
category: "docs"
tags: [docs, integrations, providers, metal]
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

# Metal integrations

> Integrate with Metal using LangChain Python.

This page covers how to use [Metal](https://getmetal.io) within LangChain.

## What is metal?

Metal is a  managed retrieval & memory platform built for production. Easily index your data into `Metal` and run semantic search and retrieval on it.

## Quick start

Get started by [creating a Metal account](https://app.getmetal.io/signup).

Then, you can easily take advantage of the `MetalRetriever` class to start retrieving your data for semantic search, prompting context, etc. This class takes a `Metal` instance and a dictionary of parameters to pass to the Metal API.

```python
from langchain_classic.retrievers import MetalRetriever
from metal_sdk.metal import Metal

metal = Metal("API_KEY", "CLIENT_ID", "INDEX_ID");
retriever = MetalRetriever(metal, params={"limit": 2})

docs = retriever.invoke("search term")
```

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/providers/metal.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
