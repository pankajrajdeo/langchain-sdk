---
title: "Microsoft Foundry Chat Models integration"
description: "Integrate with the AzureAIOpenAIApiChatModel chat model using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/chat/azure_ai"
category: "docs"
tags: [docs, integrations, chat, azure_ai]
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

# Microsoft Foundry Chat Models integration

> Integrate with the AzureAIOpenAIApiChatModel chat model using LangChain Python.

This will help you get started with `AzureAIOpenAIApiChatModel` [chat models](../../langchain/models.md).

The `AzureAIOpenAIApiChatModel` class uses the OpenAI-compatible API available in Microsoft Foundry. Microsoft Foundry has several chat models, including AzureOpenAI, Cohere, Llama, Phi-3/4, and DeepSeek-R1, among others. You can find information about their latest models and their costs, context windows, and supported input types in the [Azure docs](https://learn.microsoft.com/en-us/azure/foundry/concepts/foundry-models-overview).

Microsoft Foundry provides project-level access to models and Azure services. Use `AzureAIOpenAIApiChatModel` from `langchain-azure-ai` when your application uses a Foundry project, Azure credentials, or other Foundry capabilities.

## Overview

### Integration details

| Class | Package | Serializable | JS support | Downloads | Version |
| :- | :- | :-: | :-: | :-: | :-: |
| `ChatOpenAI` | `langchain-openai` | ✅ | ✅ | ![PyPI - Downloads](https://img.shields.io/pypi/dm/langchain-openai?style=flat-square\&label=%20) | ![PyPI - Version](https://img.shields.io/pypi/v/langchain-openai?style=flat-square\&label=%20) |
| `ChatAnthropic` | `langchain-anthropic` | ✅ | ✅ | ![PyPI - Downloads](https://img.shields.io/pypi/dm/langchain-anthropic?style=flat-square\&label=%20) | ![PyPI - Version](https://img.shields.io/pypi/v/langchain-anthropic?style=flat-square\&label=%20) |
| `AzureAIOpenAIApiChatModel` | `langchain-azure-ai` | ✅ | ❌ | ![PyPI - Downloads](https://img.shields.io/pypi/dm/langchain-azure-ai?style=flat-square\&label=%20) | ![PyPI - Version](https://img.shields.io/pypi/v/langchain-azure-ai?style=flat-square\&label=%20) |
| `AzureAIAnthropicChatModel` | `langchain-azure-ai` | ✅ | ❌ | ![PyPI - Downloads](https://img.shields.io/pypi/dm/langchain-azure-ai?style=flat-square\&label=%20) | ![PyPI - Version](https://img.shields.io/pypi/v/langchain-azure-ai?style=flat-square\&label=%20) |

### Model features

| [Tool calling](../../langchain/tools.md) | [Structured output](../../langchain/structured-output.md) | [Image input](../../langchain/messages.md#multimodal) | Audio input | Video input | [Token-level streaming](../../langchain/streaming.md) | Native async | [Token usage](../../langchain/models.md#token-usage) | [Logprobs](../../langchain/models.md#log-probabilities) |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ |

## Setup

To access `AzureAIOpenAIApiChatModel` models, you'll need to create an [Azure account](https://azure.microsoft.com/pricing/purchase-options/azure-account), get an API key, and install the `langchain-azure-ai` integration package.

### Credentials

Head to the [Azure docs](https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/sdk-overview?tabs=sync\&pivots=programming-language-python) to see how to create your deployment and generate an API key. Once your model is deployed, you click the 'get endpoint' button in Microsoft Foundry. This will show you your endpoint and api key. Once you've done this, set the environment variables:

> [tab] Shell
>
```bash
> export AZURE_AI_PROJECT_ENDPOINT="https://<resource>.services.ai.azure.com/api/projects/<project>"
```

> [tab] Python
>
```python
> import getpass
> import os
>
> if not os.getenv("AZURE_AI_PROJECT_ENDPOINT"):
>     os.environ["AZURE_AI_PROJECT_ENDPOINT"] = getpass.getpass(
>         "Enter your Azure AI project endpoint: "
>     )
```

If you want to get automated tracing of your model calls, you can also set your [LangSmith](../../langsmith/observability.md) API key:

```python
os.environ["LANGSMITH_TRACING"] = "true"
os.environ["LANGSMITH_API_KEY"] = getpass.getpass("Enter your LangSmith API key: ")
```

### Installation

The LangChain `AzureAIOpenAIApiChatModel` integration lives in the `langchain-azure-ai` package:

**pip**

```bash
pip install -qU langchain-azure-ai
```

**uv**

```bash
uv add langchain-azure-ai
```

## Instantiation

Now we can instantiate our model object and generate chat completions:

> [tab] Project quickstart
>
```python
> from azure.identity import DefaultAzureCredential
> from langchain_azure_ai.chat_models import AzureAIOpenAIApiChatModel
>
> llm = AzureAIOpenAIApiChatModel(
>     model="gpt-6.1-sol",  # your Foundry model deployment name
>     credential=DefaultAzureCredential(),
> )
```

> [tab] Model parameters
>
```python
> from langchain_azure_ai.chat_models import AzureAIOpenAIApiChatModel
> from azure.identity import DefaultAzureCredential
>
> llm = AzureAIOpenAIApiChatModel(
>     model="gpt-4o",
>     credential=DefaultAzureCredential(),
>     temperature=0,
>     max_tokens=None,
>     max_retries=2,
> )
```

## Invocation

```python
messages = [
    (
        "system",
        "You are a helpful assistant that translates English to French. Translate the user sentence.",
    ),
    ("human", "I love programming."),
]
ai_msg = llm.invoke(messages)
ai_msg
```

```text
AIMessage(content="J'adore programmer.", additional_kwargs={}, response_metadata={'model': 'gpt-4o-2024-05-13', 'token_usage': {'input_tokens': 31, 'output_tokens': 4, 'total_tokens': 35}, 'finish_reason': 'stop'}, id='run-c082dffd-b1de-4b3f-943f-863836663ddb-0', usage_metadata={'input_tokens': 31, 'output_tokens': 4, 'total_tokens': 35})
```

```python
print(ai_msg.content)
```

```text
J'adore programmer.
```

## Anthropic Claude models

Use `AzureAIAnthropicChatModel` to call Claude models deployed in Microsoft Foundry through the `/anthropic` endpoint with Microsoft Entra ID or API key authentication.

> [tab] Project endpoint
>
```python
> from azure.identity import DefaultAzureCredential
> from langchain_azure_ai.chat_models import AzureAIAnthropicChatModel
>
> claude = AzureAIAnthropicChatModel(
>     project_endpoint="https://<resource>.services.ai.azure.com/api/projects/<project>",
>     credential=DefaultAzureCredential(),
>     model="claude-sonnet-4-5",  # your Claude deployment name
> )
> claude.invoke("Translate 'hi!' from English into Italian.").pretty_print()
```

> [tab] Resource endpoint
>
```python
> from azure.identity import DefaultAzureCredential
> from langchain_azure_ai.chat_models import AzureAIAnthropicChatModel
>
> claude = AzureAIAnthropicChatModel(
>     endpoint="https://<resource>.services.ai.azure.com",
>     credential=DefaultAzureCredential(),
>     model="claude-sonnet-4-5",  # your Claude deployment name
> )
> claude.invoke("Translate 'hi!' from English into Italian.").pretty_print()
```

When both `project_endpoint` and `endpoint` are omitted, `AzureAIAnthropicChatModel` resolves `AZURE_AI_PROJECT_ENDPOINT`, then `FOUNDRY_PROJECT_ENDPOINT`, as the project endpoint. If neither is set, it falls back to `ANTHROPIC_FOUNDRY_RESOURCE` as a bare Foundry resource name (for example, `my-resource`); pass full URLs via `endpoint`.

When `credential` is omitted, `AzureAIAnthropicChatModel` defaults to `DefaultAzureCredential()` and ignores `OPENAI_API_KEY` and `ANTHROPIC_API_KEY`. For API key authentication, pass `credential="<your-api-key>"` with `endpoint` or `project_endpoint`. Do not use `init_chat_model("azure_ai:...")` as it resolves to `AzureAIOpenAIApiChatModel`, not `AzureAIAnthropicChatModel`.

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/chat/azure_ai.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
