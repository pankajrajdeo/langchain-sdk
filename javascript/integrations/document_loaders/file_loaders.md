---
title: "File loader integrations"
description: "Integrate with file loaders using LangChain JavaScript."
source: "https://docs.langchain.com/oss/javascript/integrations/document_loaders/file_loaders"
category: "docs"
tags: [docs, javascript, integrations, document_loaders, file_loaders]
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

# File loader integrations

> Integrate with file loaders using LangChain JavaScript.

> [!TIP]
>
> **Compatibility**
>
> Only available on Node.js.

These loaders are used to load files given a filesystem path or a Blob object.

## All document loaders

> [card] [Multiple individual files](file_loaders/multi_file.md)

> [card] [JSON files](file_loaders/json.md)

> [card] [JSONLines files](file_loaders/jsonlines.md)

> [card] [TextLoader](file_loaders/text.md)

> [!NOTE]
>
> If you'd like to contribute an integration, see [Contributing integrations](../../contributing.md#add-a-new-integration).

***

[Connect these docs](../../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/document_loaders/file_loaders/index.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
