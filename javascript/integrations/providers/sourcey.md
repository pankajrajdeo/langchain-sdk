---
title: "Sourcey integrations"
description: "Retrieve from published Sourcey docs sites using LangChain JavaScript."
source: "https://docs.langchain.com/oss/javascript/integrations/providers/sourcey"
category: "docs"
tags: [docs, javascript, integrations, providers, sourcey]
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

# Sourcey integrations

> Retrieve from published Sourcey docs sites using LangChain JavaScript.

[Sourcey](https://sourcey.com) builds static docs sites.

Use `langchain-sourcey` to retrieve from a published Sourcey docs site. It
reads `search-index.json`, uses `llms-full.txt` when present, and returns
canonical page URLs for citation.

## Installation and setup

Install `langchain-sourcey`:

**npm**

```bash
npm install langchain-sourcey @langchain/core
```

**yarn**

```bash
yarn add langchain-sourcey @langchain/core
```

**pnpm**

```bash
pnpm add langchain-sourcey @langchain/core
```

No API key is required.

Point the retriever at the root of a published Sourcey docs build. It reads
`search-index.json` for candidate pages and `llms-full.txt` for full-page
content when that file is present.

## Retriever

You can use [`SourceyRetriever`](../retrievers/sourcey.md) in a
standard retrieval pipeline.

```typescript
import { SourceyRetriever } from "langchain-sourcey";
```

See the [usage example](../retrievers/sourcey.md) or the
[Sourcey guide](https://sourcey.com/docs/guides/guide-langchain-retriever).

***

[Connect these docs](../../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/providers/sourcey.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
