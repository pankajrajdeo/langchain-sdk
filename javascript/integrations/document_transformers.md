---
title: "Document transformer integrations"
description: "Integrate with document transformers using LangChain JavaScript."
source: "https://docs.langchain.com/oss/javascript/integrations/document_transformers"
category: "docs"
tags: [docs, javascript, integrations, document_transformers]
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

# Document transformer integrations

> Integrate with document transformers using LangChain JavaScript.

Document transformers take a sequence of documents and transform them—for example by adding metadata tags or compressing documents using an LLM.

## All document transformers

| Integration | Downloads |
| :- | :- |
| [`OpenAI functions metadata tagger -`](document_transformers/openai_metadata_tagger.md) | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/openai?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/openai) |

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/document_transformers/index.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
