---
title: "Web search"
description: "Add web search powered by Parallel to LangSmith Managed Agents without a separate account or API key."
source: "https://docs.langchain.com/langsmith/javascript/managed-agents-search"
category: "docs"
tags: [docs, langsmith, javascript, managed-agents-search]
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

# Web search

> Add web search powered by Parallel to LangSmith Managed Agents without a separate account or API key.

[LangSmith Managed Agents](managed-agents-overview.md) includes built-in web search powered by [Parallel](https://parallel.ai). Give your agent access to current information from the web to help answer questions.

LangSmith manages the search infrastructure, so you can add search without hosting a service or creating a separate Parallel account or API key. The integration offers zero data retention.

> [!NOTE]
>
> Built-in search is available only on LangSmith Plus and Startup plans. Usage is free during private beta.
>
> Built-in search uses [Tool Gateway](../tool-gateway.md) endpoints, so it is available only in the regions Tool Gateway supports. [BYOC](../byoc.md) data planes cannot use it.

## Before you begin

You need an existing [LangSmith Managed Agents project](managed-agents-quickstart.md), your LangSmith workspace ID, and a personal LangSmith API key for use in Studio.

> [!NOTE]
>
> Built-in search with `"auth": "langsmith"` requires `managed-deepagents` version 0.10.5 or later.

## Add Parallel search

To add Parallel search to your agent:

### Step 1. Set your workspace ID

In your project's `.env` file, set your LangSmith workspace ID:

**.env**

```shell
LANGSMITH_WORKSPACE_ID=YOUR_WORKSPACE_ID
```

### Step 2. Set your LangSmith API key

In the same `.env` file, set a personal LangSmith API key for use in Studio:

**.env**

```shell
LANGSMITH_API_KEY=YOUR_LANGSMITH_API_KEY
```

You do not need a Parallel API key.

### Step 3. Configure the search server

If the file already defines `mcp`, add `Parallel` to the existing `servers` map. Define `mcp` only once.

> [tab] Python
>
> Add `Parallel` to the `servers` map in `tools/mcp.py`.
>
**tools/mcp.py**

```python
> from managed_deepagents import define_mcp
>
> mcp = define_mcp(
>     servers={
>         "Parallel": {
>             "transport": "http",
>             "url": "https://api.smith.langchain.com/v1/managed-tools/servers/parallel/mcp",
>             "auth": "langsmith",
>         },
>     },
> )
```

> [tab] TypeScript
>
> Add `Parallel` to the `servers` map in `tools/mcp.ts`.
>
**tools/mcp.ts**

```typescript
> import { defineMcp } from "managed-deepagents";
>
> export const mcp = defineMcp({
>   servers: {
>     "Parallel": {
>       transport: "http",
>       url: "https://api.smith.langchain.com/v1/managed-tools/servers/parallel/mcp",
>       auth: "langsmith",
>     },
>   },
> });
```

Your agent can now use Parallel search alongside its other tools.

## Terms of use

Your use of this integration must comply with Parallel's terms of service, including its restrictions on prohibited or abusive use.

## See also

* [Connect to MCP servers](managed-agents-mcp-connectors.md)
* [Use Tool Gateway tools](managed-agents-mcp-connectors.md#use-tool-gateway-tools)
* [Add custom tools](managed-agents-tools.md)

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-search.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
