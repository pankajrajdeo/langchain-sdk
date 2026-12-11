---
title: "Cohere integration"
description: "Integrate with the Cohere LLM using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/llms/cohere"
category: "docs"
tags: [docs, integrations, llms, cohere]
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

# Cohere integration

> Integrate with the Cohere LLM using LangChain Python.

> [!WARNING]
>
> **You are currently on a page documenting the use of Cohere models as text completion models. Many popular Cohere models are [chat completion models](../../langchain/models.md).**
>
> You may be looking for [this page instead](../chat/cohere.md).

> [Cohere](https://cohere.ai/about) is a Canadian startup that provides natural language processing models that help companies improve human-machine interactions.

Head to the [API reference](https://reference.langchain.com/python/langchain-cohere/llms/Cohere) for detailed documentation of all attributes and methods.

## Setup

The integration lives in the `langchain-community` package. We also need to install the `cohere` package itself. We can install these with:

> [!WARNING]
>
> The `langchain-community` package is no longer maintained. Examples that import from `langchain_community` may be outdated or broken. Use with caution.

### Credentials

We'll need to get a [Cohere API key](https://cohere.com/) and set the `COHERE_API_KEY` environment variable:

```python
import getpass
import os

if "COHERE_API_KEY" not in os.environ:
    os.environ["COHERE_API_KEY"] = getpass.getpass()
```

### Installation

```python
pip install -U langchain-community langchain-cohere
```

It's also helpful (but not needed) to set up [LangSmith](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=oss-python-integrations-llms-cohere) for best-in-class observability

```python
os.environ["LANGSMITH_TRACING"] = "true"
# os.environ["LANGSMITH_API_KEY"] = getpass.getpass()
```

## Invocation

Cohere supports all [LLM](../../langchain/models.md) functionality:

```python
from langchain_cohere import Cohere
from langchain.messages import HumanMessage
```

```python
model = Cohere(max_tokens=256, temperature=0.75)
```

```python
message = "Knock knock"
model.invoke(message)
```

```text
" Who's there?"
```

```python
await model.ainvoke(message)
```

```text
" Who's there?"
```

```python
for chunk in model.stream(message):
    print(chunk, end="", flush=True)
```

```text
 Who's there?
```

```python
model.batch([message])
```

```text
[" Who's there?"]
```

***

## API reference

For detailed documentation of all `Cohere` llm features and configurations head to the [API reference](https://reference.langchain.com/python/langchain-cohere/llms/Cohere)

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/llms/cohere.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
