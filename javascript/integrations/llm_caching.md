---
title: "Cache integrations"
description: "Integrate with caches using LangChain JavaScript."
source: "https://docs.langchain.com/oss/javascript/integrations/llm_caching"
category: "docs"
tags: [docs, javascript, integrations, llm_caching]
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

# Cache integrations

> Integrate with caches using LangChain JavaScript.

[Caching LLM calls](../langchain/models.md#prompt-caching) can be useful for testing, cost savings, and speed.

Below are some integrations that allow you to cache results of individual LLM calls using different caches with different strategies.

| Integration | Downloads |
| :- | :- |
| [`BetterDB Agent Cache`](https://www.betterdb.com/ai) | [  ![Downloads per month](https://img.shields.io/npm/dm/@betterdb/agent-cache?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@betterdb/agent-cache) |
| [`Azure Cosmos DB NoSQL semantic`](llm_caching/azure_cosmosdb_nosql.md) | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/azure-cosmosdb?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/azure-cosmosdb) |
| [`BetterDB Semantic Cache`](https://www.betterdb.com/ai) | [  ![Downloads per month](https://img.shields.io/npm/dm/@betterdb/semantic-cache?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@betterdb/semantic-cache) |

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/llm_caching/index.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
