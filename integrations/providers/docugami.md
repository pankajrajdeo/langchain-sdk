---
title: "Docugami integrations"
description: "Integrate with Docugami using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/providers/docugami"
category: "docs"
tags: [docs, integrations, providers, docugami]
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

# Docugami integrations

> Integrate with Docugami using LangChain Python.

> [Docugami](https://docugami.com) converts business documents into a Document XML Knowledge Graph, generating forests
> of XML semantic trees representing entire documents. This is a rich representation that includes the semantic and
> structural characteristics of various chunks in the document as an XML tree.

## Installation and setup

**pip**

```bash
pip install dgml-utils
pip install docugami-langchain
```

**uv**

```bash
uv add dgml-utils
uv add docugami-langchain
```

## Document loader

See a [usage example](../document_loaders/docugami.md).

```python
from docugami_langchain.document_loaders import DocugamiLoader
```

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/providers/docugami.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
