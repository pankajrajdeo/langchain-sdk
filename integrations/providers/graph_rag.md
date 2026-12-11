---
title: "Graph RAG integrations"
description: "Integrate with Graph RAG using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/providers/graph_rag"
category: "docs"
tags: [docs, integrations, providers, graph_rag]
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

# Graph RAG integrations

> Integrate with Graph RAG using LangChain Python.

## Overview

[Graph RAG](https://datastax.github.io/graph-rag/) provides a retriever interface
that combines **unstructured** similarity search on vectors with **structured**
traversal of metadata properties. This enables graph-based retrieval over **existing**
vector stores.

## Installation and setup

**pip**

```bash
pip install langchain-graph-retriever
```

**uv**

```bash
uv add langchain-graph-retriever
```

## Retrievers

```python
from langchain_graph_retriever import GraphRetriever
```

For more information, see the [Graph RAG Integration Guide](../retrievers/graph_rag.md).

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/providers/graph_rag.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
