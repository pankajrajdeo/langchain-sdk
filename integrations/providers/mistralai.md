---
title: "MistralAI integrations"
description: "Integrate with MistralAI using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/providers/mistralai"
category: "docs"
tags: [docs, integrations, providers, mistralai]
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

# MistralAI integrations

> Integrate with MistralAI using LangChain Python.

> [Mistral AI](https://docs.mistral.ai/api/) is a platform that offers hosting for their powerful open source models.

## Installation and setup

A valid [API key](https://console.mistral.ai/users/api-keys/) is needed to communicate with the API.

You will also need the `langchain-mistralai` package:

**pip**

```bash
pip install langchain-mistralai
```

**uv**

```bash
uv add langchain-mistralai
```

## Chat models

### ChatMistralAI

See a [usage example](../chat/mistralai.md).

```python
from langchain_mistralai.chat_models import ChatMistralAI
```

## Embedding models

### MistralAIEmbeddings

See a [usage example](../embeddings/mistralai.md).

```python
from langchain_mistralai import MistralAIEmbeddings
```

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/providers/mistralai.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
