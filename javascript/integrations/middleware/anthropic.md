---
title: "Anthropic integration"
description: "Integrate with the Anthropic middleware using LangChain JavaScript."
source: "https://docs.langchain.com/oss/javascript/integrations/middleware/anthropic"
category: "docs"
tags: [docs, javascript, integrations, middleware, anthropic]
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

# Anthropic integration

> Integrate with the Anthropic middleware using LangChain JavaScript.

Middleware specifically designed for Anthropic's Claude models. Learn more about [middleware](../../langchain/middleware/overview.md).

| Middleware | Description |
| - | - |
| [Prompt caching](#prompt-caching) | Reduce costs by caching repetitive prompt prefixes |

## Prompt caching

Reduce costs and latency by caching static or repetitive prompt content (like system prompts, tool definitions, and conversation history) on Anthropic's servers. The middleware enables automatic prompt caching. Anthropic places the cache breakpoint on the last cacheable block in the request.

Prompt caching is useful for the following:

* Applications with long, static system prompts that don't change between requests
* Agents with many tool definitions that remain constant across invocations
* Conversations where early message history is reused across multiple turns
* High-volume deployments where reducing API costs and latency is critical

> [!TIP]
>
> For simpler use cases, you can also use [prompt caching](../chat/anthropic.md#prompt-caching) on the chat model by passing `cache_control` at invocation time without middleware. Use the middleware to enable caching for agent model calls once they reach a message threshold.

> [!NOTE]
>
> Anthropic only caches prefixes that meet the [minimum token count for the model](https://platform.claude.com/docs/en/build-with-claude/prompt-caching#cache-limitations).

```typescript
import { anthropicPromptCachingMiddleware, createAgent } from "langchain";

const agent = createAgent({
  model: "anthropic:claude-sonnet-4-6",
  systemPrompt: "<Your long system prompt here>",
  middleware: [anthropicPromptCachingMiddleware({ ttl: "5m" })],
});
```

> [accordion] Configuration options
>
> **ttl** `string` (default: 5m)
>
> Time to live for cached content. Valid values: `'5m'` or `'1h'`
>
> **minMessagesToCache** `number` (default: 3)
>
> Minimum number of messages before the middleware enables caching. The system prompt counts as one message.

> [accordion] Full example
>
> Set `minMessagesToCache: 1` to enable caching on the first request. Replace the placeholder with a system prompt long enough to meet the model's minimum token count.
>
> Pass the first invocation's messages to the second invocation to preserve the prompt prefix. Within the cache TTL, Anthropic can reuse the matching prefix instead of processing it again.
>
```typescript
> import {
>   anthropicPromptCachingMiddleware,
>   createAgent,
>   HumanMessage,
> } from "langchain";
>
> const agent = createAgent({
>   model: "anthropic:claude-sonnet-4-6",
>   systemPrompt: "<Your long system prompt here>",
>   middleware: [
>     anthropicPromptCachingMiddleware({ minMessagesToCache: 1, ttl: "5m" }),
>   ],
> });
>
> const first = await agent.invoke({
>   messages: [new HumanMessage("Hi, my name is Bob")],
> });
>
> const second = await agent.invoke({
>   messages: [...first.messages, new HumanMessage("What's my name?")],
> });
```

***

[Connect these docs](../../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/middleware/anthropic.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
