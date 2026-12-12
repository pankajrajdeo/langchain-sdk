---
title: "LLM Gateway"
description: "Route model calls from your agents through one LangSmith endpoint, with each call traced in LangSmith and governed by your organization's policies."
source: "https://docs.langchain.com/langsmith/llm-gateway"
category: "docs"
tags: [docs, langsmith, llm-gateway]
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

# LLM Gateway

> Route model calls from your agents through one LangSmith endpoint, with each call traced in LangSmith and governed by your organization's policies.

> [!NOTE]
>
> The LLM Gateway is in [beta](release-stages.md).

The LLM Gateway is the control layer between the agents and applications you run and the model providers your workspace has configured. Because the gateway is part of LangSmith, each call it routes becomes a LangSmith trace that records the routing and policy decisions made for it. Your application authenticates with a [LangSmith API key](create-account-api-key.md). The gateway routes each request to the provider named in its model ID, traces the call, and applies your organization's governance policies. [Tool Gateway](tool-gateway.md) applies credentials and policies to the tool calls your agents make to MCP servers.

Without the gateway, each application and deployment holds its own provider keys. Reliability, spend, and data controls are set up separately for each provider account. With the gateway, provider keys stay in LangSmith, and [model fallbacks](llm-gateway-fallbacks.md), [spend limits](llm-gateway-spend-policies.md), [rate limits](llm-gateway-rate-limit-policies.md), and [data policies](llm-gateway-data-policy.md) apply to every call in their scope. When a fallback fires or a policy blocks a call, the [trace](llm-gateway-traces.md) shows each attempt and policy check. Moreover, policy violations surface in [LangSmith Engine](engine.md) for triage.

## Choose a request format

The gateway accepts OpenAI Chat Completions, Anthropic Messages, and OpenAI Responses requests. The request format and the provider are independent: a Chat Completions request can call an Anthropic model, and the gateway translates the request and response when the provider uses a different native format. Keep the format your application already uses, and switch providers by changing the model ID. For endpoints, model ID syntax, and translation behavior, see [API formats](llm-gateway-api-formats.md).

LangChain chat models and Deep Agents reach the gateway through the `LANGSMITH_GATEWAY` environment variable. This variable uses [direct model access](llm-gateway-direct-model-access.md) in each provider's native format, so no translation applies. A `langsmith:` model string, such as `langsmith:anthropic/claude-opus-5-5`, calls the standard endpoint in Responses format instead. Translation applies on that path, and [Anthropic prompt caching](llm-gateway-api-formats.md#use-prompt-caching) needs an explicit caching field.

For OpenAI, Azure Foundry, and Gemini Enterprise Agent Platform (Vertex AI) embeddings, use the provider-specific [embeddings endpoints](llm-gateway-direct-model-access.md#create-embeddings). These routes keep each provider's native embeddings format.

## Choose how credentials are managed

The gateway calls each provider with a credential that LangSmith holds: your own provider key, stored as a workspace secret, or [Gateway Credits](llm-gateway-credits.md), which LangChain bills to your LangSmith account. For every credential source and who bills it, see [Provider authentication](llm-gateway-provider-authentication.md#choose-a-credential-source).

## Next steps

Start with the guide for your role:

> [card] [Set up the gateway for your organization](llm-gateway-admin-setup.md)
>
> Complete the initial setup to route requests through the gateway.

> [card] [Send your first request](llm-gateway-first-request.md)
>
> Send a request from the Simulator, call the gateway from your code, and view the trace.

For further questions, contact [LangChain support](https://support.langchain.com).

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/llm-gateway.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
