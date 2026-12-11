---
title: "AI/ML API integrations"
description: "Integrate with AI/ML API using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/providers/aimlapi"
category: "docs"
tags: [docs, integrations, providers, aimlapi]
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

# AI/ML API integrations

> Integrate with AI/ML API using LangChain Python.

> [AI/ML API](https://aimlapi.com/app/?utm_source=langchain\&utm_medium=github\&utm_campaign=integration) provides a single API for accessing 300+ hosted foundation models (DeepSeek, Gemini, GPT, and more) with enterprise-grade uptime and throughput.

## Installation and setup

* Install the AI/ML API integration package.

```bash
  pip install langchain-aimlapi
```

* Create an account at [aimlapi.com](https://aimlapi.com/app/?utm_source=langchain\&utm_medium=github\&utm_campaign=integration) and generate an API key.

* Authenticate by setting the `AIMLAPI_API_KEY` environment variable.

```python
import os

os.environ["AIMLAPI_API_KEY"] = "aimlapi_..."
```

## Chat models

See a [usage example](https://docs.aimlapi.com/).

```python
from langchain_aimlapi import ChatAimlapi
```

## LLMs

See a [usage example](../llms/aimlapi.md).

```python
from langchain_aimlapi import AimlapiLLM
```

## Embedding models

See a [usage example](https://docs.aimlapi.com/).

```python
from langchain_aimlapi import AimlapiEmbeddings
```

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/providers/aimlapi.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
