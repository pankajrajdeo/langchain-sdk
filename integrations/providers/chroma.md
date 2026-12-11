---
title: "Chroma integrations"
description: "Integrate with Chroma using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/providers/chroma"
category: "docs"
tags: [docs, integrations, providers, chroma]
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

# Chroma integrations

> Integrate with Chroma using LangChain Python.

> [Chroma](https://docs.trychroma.com/docs/overview/getting-started) is a database for building AI applications with embeddings.

## Installation and setup

**pip**

```bash
pip install langchain-chroma
```

**uv**

```bash
uv add langchain-chroma
```

## VectorStore

There exists a wrapper around Chroma vector databases, allowing you to use it as a vectorstore,
whether for semantic search or example selection.

```python
from langchain_chroma import Chroma
```

For a more detailed walkthrough of the Chroma wrapper, see [this notebook](../vectorstores/chroma.md).

## Retriever

```python
from langchain_classic.retrievers import SelfQueryRetriever
```

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/providers/chroma.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
