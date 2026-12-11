---
title: "Together AI integration"
description: "Integrate with the Together AI LLM using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/llms/together"
category: "docs"
tags: [docs, integrations, llms, together]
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

# Together AI integration

> Integrate with the Together AI LLM using LangChain Python.

> [!WARNING]
>
> **You are currently on a page documenting the use of Together AI models as text completion models. Many popular Together AI models are [chat completion models](../../langchain/models.md).**
>
> You may be looking for [this page instead](../chat/together.md).

[Together AI](https://www.together.ai/) offers an API to query [50+ leading open-source models](https://docs.together.ai/docs/inference-models) in a couple lines of code.

This example goes over how to use LangChain to interact with Together AI models.

## Installation

```python
pip install -U langchain-together
```

## Environment

To use Together AI, you'll need an API key which you can find here:
[api.together.ai/settings/api-keys](https://api.together.ai/settings/api-keys). This can be passed in as an init param
`together_api_key` or set as environment variable `TOGETHER_API_KEY`.

## Example

```python
# Querying chat models with Together AI

from langchain_together import ChatTogether

# choose from our 50+ models here: https://docs.together.ai/docs/inference-models
chat = ChatTogether(
    # together_api_key="YOUR_API_KEY",
    model="meta-llama/Llama-3-70b-chat-hf",
)

# stream the response back from the model
for m in chat.stream("Tell me fun things to do in NYC"):
    print(m.text, end="", flush=True)

# if you don't want to do streaming, you can use the invoke method
# chat.invoke("Tell me fun things to do in NYC")
```

```python
# Querying code and language models with Together AI

from langchain_together import Together

llm = Together(
    model="codellama/CodeLlama-70b-Python-hf",
    # together_api_key="..."
)

print(llm.invoke("def bubble_sort(): "))
```

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/llms/together.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
