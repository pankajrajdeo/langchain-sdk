---
title: "Memgraph integrations"
description: "Integrate with Memgraph using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/providers/memgraph"
category: "docs"
tags: [docs, integrations, providers, memgraph]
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

# Memgraph integrations

> Integrate with Memgraph using LangChain Python.

> Memgraph is a high-performance, in-memory graph database that is optimized for real-time queries and analytics.
> Get started with Memgraph by visiting [their website](https://memgraph.com/).

## Installation and setup

* Install the Python SDK with `pip install langchain-memgraph`

## MemgraphQAChain

There exists a wrapper around Memgraph database that allows you to generate Cypher statements based on the user input
and use them to retrieve relevant information from the database.

```python
from langchain_memgraph.chains.graph_qa import MemgraphQAChain
from langchain_memgraph.graphs.memgraph import MemgraphLangChain
```

See a [usage example](../graphs/memgraph.md)

## Constructing a knowledge graph from unstructured data

You can use the integration to construct a knowledge graph from unstructured data.

> [!WARNING]
>
> The `langchain-experimental` package is no longer maintained. Examples that import from `langchain_experimental` may be outdated or broken. Use with caution.

```python
from langchain_memgraph.graphs.memgraph import MemgraphLangChain
from langchain_neo4j import LLMGraphTransformer
```

See a [usage example](../graphs/memgraph.md)

## Memgraph tools and toolkit

Memgraph also provides a toolkit that allows you to interact with the Memgraph database.
See a [usage example](https://github.com/memgraph/langchain-memgraph).

```python
from langchain_memgraph import MemgraphToolkit
```

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/providers/memgraph.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
