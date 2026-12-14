---
title: "Vercel AI Gateway"
description: "Integrate with Vercel AI Gateway through the ChatOpenAI chat model using LangChain JavaScript."
source: "https://docs.langchain.com/oss/javascript/integrations/chat/vercel-ai-gateway"
category: "docs"
tags: [docs, javascript, integrations, chat, vercel-ai-gateway]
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

# Vercel AI Gateway

> Integrate with Vercel AI Gateway through the ChatOpenAI chat model using LangChain JavaScript.

[Vercel AI Gateway](https://vercel.com/docs/ai-gateway) is a single OpenAI-compatible API for models from OpenAI, Anthropic, Google, DeepSeek, and more, with provider fallbacks and spend tracking. LangChain connects to it through [`ChatOpenAI`](https://reference.langchain.com/javascript/langchain-openai/ChatOpenAI) with a custom `baseURL`.

> [!NOTE]
>
> `ChatOpenAI` might not fully support features that a gateway builds on top of the Chat Completions API. See [Chat Completions API](../chat.md#chat-completions-api) for details.

## Setup

Install `@langchain/openai` and set `AI_GATEWAY_API_KEY` to an API key you [create in Vercel](https://vercel.com/docs/ai-gateway/authentication):

```bash
npm install @langchain/openai @langchain/core
export AI_GATEWAY_API_KEY="your-api-key"
```

## Instantiation

```ts
import { ChatOpenAI } from "@langchain/openai";

const model = new ChatOpenAI({
  model: "anthropic/claude-sonnet-4-6",
  apiKey: process.env.AI_GATEWAY_API_KEY,
  configuration: {
    baseURL: "https://ai-gateway.vercel.sh/v1",
  },
});

const response = await model.invoke("Explain RAG in one sentence.");
console.log(response.contentBlocks);
```

See the [Vercel AI Gateway documentation](https://vercel.com/docs/ai-gateway) for the full model catalog, routing policies, and BYOK options.

***

[Connect these docs](../../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/chat/vercel-ai-gateway.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
