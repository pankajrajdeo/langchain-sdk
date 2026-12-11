---
title: "OpenAI integrations"
description: "Integrate with OpenAI using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/providers/openai"
category: "docs"
tags: [docs, integrations, providers, openai]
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

# OpenAI integrations

> Integrate with OpenAI using LangChain Python.

This page covers all LangChain integrations with [OpenAI](https://en.wikipedia.org/wiki/OpenAI)

## Model interfaces

> [card] [ChatOpenAI](../chat/openai.md)
>
> OpenAI chat models.

> [card] [OpenAIClassifier](../decision_models/openai_classifier.md)
>
> OpenAI decisions through the standard decision model interface shared with other providers.

> [card] [OpenAIDecisions](../decision_models/openai.md)
>
> Native OpenAI Decisions API request and response format.

> [card] [AzureChatOpenAI](../chat/azure_chat_openai.md)
>
> Azure OpenAI chat models with enterprise features.

> [card] [OpenAIEmbeddings](../embeddings/openai.md)
>
> OpenAI embedding models.

> [card] [AzureOpenAIEmbeddings](../embeddings/azure_openai.md)
>
> Azure OpenAI embedding models with enterprise features.

## Other

> [card] [OpenAI](../llms/openai.md)
>
> (Legacy) OpenAI text completion models.

> [card] [AzureOpenAI](../llms/azure_openai.md)
>
> Wrapper for (legacy) OpenAI text completion models hosted on Azure.

> [card] [OpenAIModerationMiddleware](../middleware/openai.md#content-moderation)
>
> Detect text that could be hateful, violent, etc.

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/providers/openai.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
