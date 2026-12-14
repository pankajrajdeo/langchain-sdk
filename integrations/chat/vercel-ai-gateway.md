---
title: "Vercel AI Gateway"
description: "Integrate with Vercel AI Gateway through the ChatOpenAI chat model using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/chat/vercel-ai-gateway"
category: "docs"
tags: [docs, integrations, chat, vercel-ai-gateway]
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

> Integrate with Vercel AI Gateway through the ChatOpenAI chat model using LangChain Python.

[Vercel AI Gateway](https://vercel.com/docs/ai-gateway) is a single OpenAI-compatible API for models from OpenAI, Anthropic, Google, DeepSeek, and more, with provider fallbacks and spend tracking. LangChain connects to it through [`ChatOpenAI`](https://reference.langchain.com/python/langchain-openai/chat_models/base/ChatOpenAI) with a custom `base_url`.

> [!NOTE]
>
> `ChatOpenAI` targets the official OpenAI API specifications only. It does not extract or preserve non-standard response fields that a gateway adds. See [Chat Completions API compatibility](../chat.md#chat-completions-api) for details.

## Setup

Install `langchain-openai` and set `AI_GATEWAY_API_KEY` to an API key you [create in Vercel](https://vercel.com/docs/ai-gateway/authentication):

**pip**

```bash
pip install -U "langchain[openai]"
```

**uv**

```bash
uv add "langchain[openai]"
```

```bash
export AI_GATEWAY_API_KEY="your-api-key"
```

## Instantiation

```python
import os
from langchain.chat_models import init_chat_model

model = init_chat_model(
    "openai:anthropic/claude-sonnet-4-6",
    base_url="https://ai-gateway.vercel.sh/v1",
    api_key=os.environ["AI_GATEWAY_API_KEY"],
)

response = model.invoke("Explain RAG in one sentence.")
print(response.content_blocks)
```

Or with `ChatOpenAI` directly:

```python
import os
from langchain_openai import ChatOpenAI

model = ChatOpenAI(
    model="anthropic/claude-sonnet-4-6",
    base_url="https://ai-gateway.vercel.sh/v1",
    api_key=os.environ["AI_GATEWAY_API_KEY"],
)
```

See the [Vercel AI Gateway documentation](https://vercel.com/docs/ai-gateway) for the full model catalog, routing policies, and BYOK options.

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/chat/vercel-ai-gateway.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
