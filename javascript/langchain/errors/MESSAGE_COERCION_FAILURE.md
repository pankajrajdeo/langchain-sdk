---
title: "MESSAGE_COERCION_FAILURE"
description: "This error occurs when message objects don't conform to the expected format."
source: "https://docs.langchain.com/oss/javascript/langchain/errors/MESSAGE_COERCION_FAILURE"
category: "docs"
tags: [docs, javascript, langchain, errors, message_coercion_failure]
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

# MESSAGE_COERCION_FAILURE

This error occurs when message objects don't conform to the expected format.

TODO: Add JS example

## Troubleshooting

To resolve this error:

1. **Ensure proper format**: All inputs to chat models must be an array of LangChain message classes or a supported message-like format
2. Verify no unintended stringification or transformation occurs to your messages
3. Examine the error's stack trace and add logging statements to inspect message objects before they're passed to the model

***

[Connect these docs](../../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/langchain/errors/MESSAGE_COERCION_FAILURE.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
