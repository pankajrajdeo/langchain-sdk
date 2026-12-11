---
title: "Dell integrations"
description: "Integrate with Dell using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/providers/dell"
category: "docs"
tags: [docs, integrations, providers, dell]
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

# Dell integrations

> Integrate with Dell using LangChain Python.

Dell is a global technology company that provides a range of hardware, software, and
services, including AI solutions. Their AI portfolio includes purpose-built
infrastructure for AI workloads, including Dell PowerScale storage systems optimized
for AI data management.

## PowerScale

Dell [PowerScale](https://www.dell.com/en-us/shop/powerscale-family/sf/powerscale) is
an enterprise scale out storage system that hosts industry leading OneFS filesystem
that can be hosted on-prem or deployed in the cloud.

### Installation and setup

**pip**

```bash
pip install powerscale-rag-connector[langchain]
```

**uv**

```bash
uv add powerscale-rag-connector[langchain]
```

### Document loaders

For more information, see [available PowerScale loaders](../document_loaders/powerscale.md).

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/providers/dell.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
