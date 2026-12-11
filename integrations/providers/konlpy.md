---
title: "Konlpy integrations"
description: "Integrate with Konlpy using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/providers/konlpy"
category: "docs"
tags: [docs, integrations, providers, konlpy]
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

# Konlpy integrations

> Integrate with Konlpy using LangChain Python.

> [KoNLPy](https://konlpy.org/) is a Python package for natural language processing (NLP)
> of the Korean language.

## Installation and setup

You need to install the `konlpy` python package.

**pip**

```bash
pip install konlpy
```

**uv**

```bash
uv add konlpy
```

## Text splitter

```python
from langchain_text_splitters import KonlpyTextSplitter
```

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/providers/konlpy.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
