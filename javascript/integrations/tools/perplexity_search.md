---
title: "PerplexitySearchResults integration"
description: "Integrate with the PerplexitySearchResults tool using LangChain JavaScript."
source: "https://docs.langchain.com/oss/javascript/integrations/tools/perplexity_search"
category: "docs"
tags: [docs, javascript, integrations, tools, perplexity_search]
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

# PerplexitySearchResults integration

> Integrate with the PerplexitySearchResults tool using LangChain JavaScript.

The [Perplexity Search API](https://docs.perplexity.ai/docs/search/quickstart) returns real-time, grounded web search results. `PerplexitySearchResults` is a LangChain [tool](../tools.md) wrapper that lets agents query the API and receive a JSON array of search results.

## Overview

### Integration details

| Class | Package | [PY support](../../../integrations/tools/perplexity_search.md) | Version |
| :- | :- | :-: | :-: |
| [`PerplexitySearchResults`](https://reference.langchain.com/javascript/langchain-perplexity/PerplexitySearchResults) | [`@langchain/perplexity`](https://www.npmjs.com/package/@langchain/perplexity) | ✅ | ![NPM - Version](https://img.shields.io/npm/v/@langchain/perplexity?style=flat-square\&label=%20&) |

## Setup

The integration lives in the `@langchain/perplexity` package:

**npm**

```bash
npm install @langchain/perplexity @langchain/core
```

**yarn**

```bash
yarn add @langchain/perplexity @langchain/core
```

**pnpm**

```bash
pnpm add @langchain/perplexity @langchain/core
```

### Credentials

Set up a [Perplexity API key](https://www.perplexity.ai/account/api/keys) and set it as an environment variable named `PERPLEXITY_API_KEY`:

```typescript
process.env.PERPLEXITY_API_KEY = "your-api-key";
```

It's also helpful (but not needed) to set up [LangSmith](https://smith.langchain.com/?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=oss-javascript-integrations-tools-perplexity_search) for best-in-class observability:

```typescript
process.env.LANGSMITH_TRACING = "true";
process.env.LANGSMITH_API_KEY = "your-api-key";
```

## Instantiation

```typescript
import { PerplexitySearchResults } from "@langchain/perplexity";

const tool = new PerplexitySearchResults({
  maxResults: 5,
  // searchDomainFilter: ["wikipedia.org"],
  // searchRecencyFilter: "week",
});
```

Constructor options include `maxResults`, `country`, `searchDomainFilter`, `searchRecencyFilter`, `searchAfterDate`, and `searchBeforeDate`. See the [Perplexity Search API parameters](https://docs.perplexity.ai/docs/search/quickstart) for details.

## Invocation

### Direct call

```typescript
const result = await tool.invoke("Who won the most recent FIFA World Cup?");
console.log(result);
```

The tool returns a JSON-encoded array of search results, each with `title`, `url`, `snippet`, `date`, and `last_updated`.

### Use with an agent

```typescript
import { ChatAnthropic } from "@langchain/anthropic";
import { createReactAgent } from "@langchain/langgraph/prebuilt";

const llm = new ChatAnthropic({ model: "claude-haiku-4-5" });

const agent = createReactAgent({
  llm,
  tools: [tool],
});

const response = await agent.invoke({
  messages: [
    { role: "user", content: "What's the latest news on the Mars Sample Return mission?" },
  ],
});
```

## API reference

For detailed documentation of all `PerplexitySearchResults` features and configurations head to the [API reference](https://reference.langchain.com/javascript/langchain-perplexity/PerplexitySearchResults).

***

[Connect these docs](../../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/tools/perplexity_search.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
