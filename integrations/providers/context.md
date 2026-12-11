---
title: "Context integrations"
description: "Integrate with Context using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/providers/context"
category: "docs"
tags: [docs, integrations, providers, context]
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

# Context integrations

> Integrate with Context using LangChain Python.

> [Context](https://context.ai/) provides user analytics for LLM-powered products and features.

## Installation and setup

We need to install the  `context-python` Python package:

**pip**

```bash
pip install context-python
```

**uv**

```bash
uv add context-python
```

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/providers/context.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
