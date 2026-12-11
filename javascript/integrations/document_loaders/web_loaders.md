---
title: "Web loader integrations"
description: "Integrate with web loaders using LangChain JavaScript."
source: "https://docs.langchain.com/oss/javascript/integrations/document_loaders/web_loaders"
category: "docs"
tags: [docs, javascript, integrations, document_loaders, web_loaders]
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

# Web loader integrations

> Integrate with web loaders using LangChain JavaScript.

These loaders are used to load web resources. They do not involve the local file system.

## All web loaders

> [card] [Google Cloud SQL for PostgreSQL](web_loaders/google_cloudsql_pg.md)

> [card] [LangSmith](web_loaders/langsmith.md)

> [card] [Soniox](web_loaders/soniox.md)

> [!NOTE]
>
> If you'd like to contribute an integration, see [Contributing integrations](../../contributing.md#add-a-new-integration).

***

[Connect these docs](../../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/document_loaders/web_loaders/index.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
