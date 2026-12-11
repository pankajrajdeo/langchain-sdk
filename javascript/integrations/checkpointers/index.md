---
title: "Checkpointer integrations"
description: "Integrate with checkpointer backends for LangGraph persistence using LangChain JavaScript."
source: "https://docs.langchain.com/oss/javascript/integrations/checkpointers/index"
category: "docs"
tags: [docs, javascript, integrations, checkpointers]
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

# Checkpointer integrations

> Integrate with checkpointer backends for LangGraph persistence using LangChain JavaScript.

Checkpointers enable [persistence](../../langgraph/persistence.md) in LangGraph, allowing agents to save and resume state across interactions.

To implement your own checkpointer for a custom storage backend, see [Build a custom checkpointer](../../langgraph/checkpointers.md#build-a-custom-checkpointer).

| Integration | Downloads |
| :- | :- |
| [`MemorySaver`](https://reference.langchain.com/javascript/langchain-langgraph/index/MemorySaver) | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/langgraph-checkpoint?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/langgraph-checkpoint) |
| [`PostgresSaver`](https://reference.langchain.com/javascript/langchain-langgraph-checkpoint-postgres/index/PostgresSaver) | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/langgraph-checkpoint-postgres?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/langgraph-checkpoint-postgres) |
| [`MongoDBSaver`](https://reference.langchain.com/javascript/langchain-langgraph-checkpoint-mongodb/MongoDBSaver) | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/langgraph-checkpoint-mongodb?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/langgraph-checkpoint-mongodb) |
| [`SqliteSaver`](https://reference.langchain.com/javascript/langchain-langgraph-checkpoint-sqlite/SqliteSaver) | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/langgraph-checkpoint-sqlite?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/langgraph-checkpoint-sqlite) |
| [`RedisSaver`](https://www.npmjs.com/package/@langchain/langgraph-checkpoint-redis) | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/langgraph-checkpoint-redis?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/langgraph-checkpoint-redis) |
| [`BetterDBSaver`](https://www.betterdb.com/ai) | [  ![Downloads per month](https://img.shields.io/npm/dm/@betterdb/agent-cache?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@betterdb/agent-cache) |

For usage details, see [Checkpointers](../../langgraph/checkpointers.md#checkpointer-libraries).

***

[Connect these docs](../../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/checkpointers/index.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
