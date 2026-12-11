---
title: "Errors"
description: "This page contains guides around resolving common errors you may find while building with LangChain and LangGraph."
source: "https://docs.langchain.com/oss/javascript/common-errors"
category: "docs"
tags: [docs, javascript, common-errors]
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

# Errors

This page contains guides around resolving common errors you may find while building with LangChain and LangGraph.

Errors referenced below will have an `lc_error_code` property corresponding to one of the below codes when they are thrown in code.

| Error code |
| - |
| [GRAPH\_RECURSION\_LIMIT](langgraph/errors/GRAPH_RECURSION_LIMIT.md) |
| [INVALID\_CHAT\_HISTORY](langgraph/errors/INVALID_CHAT_HISTORY.md) |
| [INVALID\_CONCURRENT\_GRAPH\_UPDATE](langgraph/errors/INVALID_CONCURRENT_GRAPH_UPDATE.md) |
| [INVALID\_GRAPH\_NODE\_RETURN\_VALUE](langgraph/errors/INVALID_GRAPH_NODE_RETURN_VALUE.md) |
| [INVALID\_PROMPT\_INPUT](langchain/errors/INVALID_PROMPT_INPUT.md) |
| [INVALID\_TOOL\_RESULTS](langchain/errors/INVALID_TOOL_RESULTS.md) |
| [MESSAGE\_COERCION\_FAILURE](langchain/errors/MESSAGE_COERCION_FAILURE.md) |
| [MISSING\_CHECKPOINTER](langgraph/errors/MISSING_CHECKPOINTER.md) |
| [MODEL\_AUTHENTICATION](langchain/errors/MODEL_AUTHENTICATION.md) |
| [MODEL\_NOT\_FOUND](langchain/errors/MODEL_NOT_FOUND.md) |
| [MODEL\_RATE\_LIMIT](langchain/errors/MODEL_RATE_LIMIT.md) |
| [MULTIPLE\_SUBGRAPHS](langgraph/errors/MULTIPLE_SUBGRAPHS.md) |
| [OUTPUT\_PARSING\_FAILURE](langchain/errors/OUTPUT_PARSING_FAILURE.md) |

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/common-errors.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
