---
title: "Jsonlines files - integration"
description: "Integrate with the Jsonlines files - document loader using LangChain JavaScript."
source: "https://docs.langchain.com/oss/javascript/integrations/document_loaders/file_loaders/jsonlines"
category: "docs"
tags: [docs, javascript, integrations, document_loaders, file_loaders, jsonlines]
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

# Jsonlines files - integration

> Integrate with the Jsonlines files - document loader using LangChain JavaScript.

This example goes over how to load data from JSONLines or JSONL files. The second argument is a JSONPointer to the property to extract from each JSON object in the file. One document will be created for each JSON object in the file.

Example JSONLines file:

```json
{"html": "This is a sentence."}
{"html": "This is another sentence."}
```

Example code:

```typescript
import { JSONLinesLoader } from "@langchain/classic/document_loaders/fs/json";

const loader = new JSONLinesLoader(
  "src/document_loaders/example_data/example.jsonl",
  "/html"
);

const docs = await loader.load();
/*
[
  Document {
    "metadata": {
      "blobType": "application/jsonl+json",
      "line": 1,
      "source": "blob",
    },
    "pageContent": "This is a sentence.",
  },
  Document {
    "metadata": {
      "blobType": "application/jsonl+json",
      "line": 2,
      "source": "blob",
    },
    "pageContent": "This is another sentence.",
  },
]
*/
```

***

[Connect these docs](../../../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/document_loaders/file_loaders/jsonlines.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
