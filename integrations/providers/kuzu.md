---
title: "Kùzu integrations"
description: "Integrate with Kùzu using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/providers/kuzu"
category: "docs"
tags: [docs, integrations, providers, kuzu]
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

# Kùzu integrations

> Integrate with Kùzu using LangChain Python.

> [Kùzu](https://kuzudb.com/) is an embeddable, scalable, extremely fast graph database.
> It is permissively licensed with an MIT license, and you can see its source code on [GitHub](https://github.com/kuzudb/kuzu).

> Key characteristics of Kùzu:
>
> * Performance and scalability: Implements modern, state-of-the-art join algorithms for graphs.
> * Usability: Very easy to set up and get started with, as there are no servers (embedded architecture).
> * Interoperability: Can conveniently scan and copy data from external columnar formats, CSV, JSON and relational databases.
> * Structured property graph model: Implements the property graph model, with added structure.
> * Cypher support: Allows convenient querying of the graph in Cypher, a declarative query language.

> Get started with Kùzu by visiting their [documentation](https://docs.kuzudb.com/).

## Installation and setup

Install the Python SDK as follows:

**pip**

```bash
pip install -U langchain-kuzu
```

**uv**

```bash
uv add langchain-kuzu
```

## Usage

## Graphs

See a [usage example](../graphs/kuzu_db.md).

```python
from langchain_kuzu.graphs.kuzu_graph import KuzuGraph
```

## Chains

See a [usage example](../graphs/kuzu_db.md#creating-kuzuqachain).

```python
from langchain_kuzu.chains.graph_qa.kuzu import KuzuQAChain
```

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/providers/kuzu.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
