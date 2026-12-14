---
title: "Tavily search integration"
description: "Integrate with the Tavily search tool using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/tools/tavily_search"
category: "docs"
tags: [docs, integrations, tools, tavily_search]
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

# Tavily search integration

> Integrate with the Tavily search tool using LangChain Python.

[Tavily's Search API](https://tavily.com) is a search engine built specifically for AI agents (LLMs), delivering real-time, accurate, and factual results at speed.

## Overview

### Integration details

| Class | Package | Serializable | [JS support](../../javascript/integrations/tools/tavily_search.md) | Version |
| :- | :- | :-: | :-: | :-: |
| [`TavilySearch`](https://reference.langchain.com/python/langchain-tavily/tavily_search/TavilySearch) | [`langchain-tavily`](https://reference.langchain.com/python/langchain-tavily/) | ✅ | ✅ | ![PyPI - Version](https://img.shields.io/pypi/v/langchain-tavily?style=flat-square\&label=%20) |

### Tool features

| [Returns artifact](../../langchain/tools.md) | Native async | Return data | Pricing |
| :-: | :-: | :-: | :-: |
| ❌ | ✅ | title, URL, content snippet, raw\_content, answer, images | 1,000 free searches / month |

## Setup

The integration lives in the `langchain-tavily` package.

```python
pip install -qU langchain-tavily
```

### Credentials

We also need to set our Tavily API key. You can get an API key by visiting [this site](https://app.tavily.com/sign-in) and creating an account.

```python
import getpass
import os

if not os.environ.get("TAVILY_API_KEY"):
    os.environ["TAVILY_API_KEY"] = getpass.getpass("Tavily API key:\n")
```

## Instantiation

Here we show how to instantiate an instance of the Tavily search tool. The tool accepts various parameters during instantiation:

* max\_results (optional, int): Maximum number of search results to return. Default is 5.
* topic (optional, str): Category of the search. Can be "general", "news", or "finance". Default is "general".
* include\_answer (optional, bool): Include an answer to original query in results. Default is False.
* include\_raw\_content (optional, bool): Include cleaned and parsed HTML of each search result. Default is False.
* include\_images (optional, bool): Include a list of query related images in the response. Default is False.
* include\_image\_descriptions (optional, bool): Include descriptive text for each image. Default is False.
* search\_depth (optional, str): Depth of the search, either "basic" or "advanced". Default is "basic".
* time\_range (optional, str): The time range back from the current date to filter results - "day", "week", "month", or "year". Default is None.
* include\_domains (optional, List\[str]): List of domains to specifically include. Default is None.
* exclude\_domains (optional, List\[str]): List of domains to specifically exclude. Default is None.

For a comprehensive overview of the available parameters, refer to the [Tavily Search API documentation](https://docs.tavily.com/documentation/api-reference/endpoint/search)

```python
from langchain_tavily import TavilySearch

tool = TavilySearch(
    max_results=5,
    topic="general",
    # include_answer=False,
    # include_raw_content=False,
    # include_images=False,
    # include_image_descriptions=False,
    # search_depth="basic",
    # time_range="day",
    # include_domains=None,
    # exclude_domains=None
)
```

## Invocation

### [Invoke directly with args](../../langchain/tools.md)

The Tavily search tool accepts the following arguments during invocation:

* `query` (required): A natural language search query
* The following arguments can also be set during invocation: `include_images`, `search_depth`, `time_range`, `include_domains`, `exclude_domains`
* For reliability and performance reasons, certain parameters that affect response size cannot be modified during invocation: `include_answer` and `include_raw_content`. These limitations prevent unexpected context window issues and ensure consistent results.

NOTE: The optional arguments are available for agents to dynamically set, if you set an argument during instantiation and then invoke the tool with a different value, the tool will use the value you passed during invocation.

```python
tool.invoke({"query": "What happened at the last wimbledon"})
```

### [Invoke with ToolCall](../../langchain/tools.md)

We can also invoke the tool with a model-generated ToolCall, in which case a ToolMessage will be returned:

```python
# This is usually generated by a model, but we'll create a tool call directly for demo purposes.
model_generated_tool_call = {
    "args": {"query": "euro 2024 host nation"},
    "id": "1",
    "name": "tavily",
    "type": "tool_call",
}
tool_msg = tool.invoke(model_generated_tool_call)

# The content is a JSON string of results
print(tool_msg.content[:400])
```

```json
{"query": "euro 2024 host nation", "follow_up_questions": null, "answer": null, "images": [], "results": [{"title": "UEFA Euro 2024 - Wikipedia", "url": "https://en.wikipedia.org/wiki/UEFA_Euro_2024", "content": "Tournament details Host country Germany Dates 14 June – 14 July Teams 24 Venue(s) 10 (in 10 host cities) Final positions Champions Spain (4th title) Runners-up England Tournament statisti
```

## Use within an agent

We can use our tools directly with an agent executor by binding the tool to the agent. This gives the agent the ability to dynamically set the available arguments to the Tavily search tool.

In the below example when we ask the agent to find "What nation hosted the Euro 2024? Include only wikipedia sources." the agent will dynamically set the arguments and invoke Tavily search tool : Invoking `tavily_search` with `{'query': 'Euro 2024 host nation', 'include_domains': ['wikipedia.org']`

> [tab] OpenAI
>
> 👉 Read the [OpenAI chat model integration docs](../chat/openai.md)
>
**pip**

```bash
> pip install -U "langchain[openai]"
```
>
**uv**

```bash
> uv add "langchain[openai]"
```
>
**init_chat_model**

```python
> import os
> from langchain.chat_models import init_chat_model
>
> os.environ["OPENAI_API_KEY"] = "sk-..."
>
> model = init_chat_model("gpt-6.1-sol")
```
>
**Model Class**

```python
> import os
> from langchain_openai import ChatOpenAI
>
> os.environ["OPENAI_API_KEY"] = "sk-..."
>
> model = ChatOpenAI(model="gpt-6.1-sol")
```

> [tab] Anthropic
>
> 👉 Read the [Anthropic chat model integration docs](../chat/anthropic.md)
>
**pip**

```bash
> pip install -U "langchain[anthropic]"
```
>
**uv**

```bash
> uv add "langchain[anthropic]"
```
>
**init_chat_model**

```python
> import os
> from langchain.chat_models import init_chat_model
>
> os.environ["ANTHROPIC_API_KEY"] = "sk-..."
>
> model = init_chat_model("claude-sonnet-4-6")
```
>
**Model Class**

```python
> import os
> from langchain_anthropic import ChatAnthropic
>
> os.environ["ANTHROPIC_API_KEY"] = "sk-..."
>
> model = ChatAnthropic(model="claude-sonnet-4-6")
```

> [tab] Azure
>
> 👉 Read the [Azure chat model integration docs](../chat/azure_chat_openai.md)
>
**pip**

```bash
> pip install -U "langchain[openai]"
```
>
**uv**

```bash
> uv add "langchain[openai]"
```
>
**init_chat_model**

```python
> import os
> from langchain.chat_models import init_chat_model
>
> os.environ["AZURE_OPENAI_API_KEY"] = "..."
> os.environ["AZURE_OPENAI_ENDPOINT"] = "..."
> os.environ["OPENAI_API_VERSION"] = "2025-03-01-preview"
>
> model = init_chat_model(
>     "azure_openai:gpt-6.1-sol",
>     azure_deployment=os.environ["AZURE_OPENAI_DEPLOYMENT_NAME"],
> )
```
>
**Model Class**

```python
> import os
> from langchain_openai import AzureChatOpenAI
>
> os.environ["AZURE_OPENAI_API_KEY"] = "..."
> os.environ["AZURE_OPENAI_ENDPOINT"] = "..."
> os.environ["OPENAI_API_VERSION"] = "2025-03-01-preview"
>
> model = AzureChatOpenAI(
>     model="gpt-6.1-sol",
>     azure_deployment=os.environ["AZURE_OPENAI_DEPLOYMENT_NAME"]
> )
```

> [tab] Google Gemini
>
> 👉 Read the [Google GenAI chat model integration docs](../chat/google_generative_ai.md)
>
**pip**

```bash
> pip install -U "langchain[google-genai]"
```
>
**uv**

```bash
> uv add "langchain[google-genai]"
```
>
**init_chat_model**

```python
> import os
> from langchain.chat_models import init_chat_model
>
> os.environ["GOOGLE_API_KEY"] = "..."
>
> model = init_chat_model("google_genai:gemini-4-hydrogen")
```
>
**Model Class**

```python
> import os
> from langchain_google_genai import ChatGoogleGenerativeAI
>
> os.environ["GOOGLE_API_KEY"] = "..."
>
> model = ChatGoogleGenerativeAI(model="gemini-4-hydrogen")
```

> [tab] AWS Bedrock
>
> 👉 Read the [AWS Bedrock chat model integration docs](../chat/bedrock.md)
>
**pip**

```bash
> pip install -U "langchain[aws]"
```
>
**uv**

```bash
> uv add "langchain[aws]"
```
>
**init_chat_model**

```python
> from langchain.chat_models import init_chat_model
>
> # Follow the steps here to configure your credentials:
> # https://docs.aws.amazon.com/bedrock/latest/userguide/getting-started.html
>
> model = init_chat_model(
>     "us.anthropic.claude-sonnet-4-6",
>     model_provider="bedrock_converse",
> )
```
>
**Model Class**

```python
> from langchain_aws import ChatBedrock
>
> model = ChatBedrock(model="us.anthropic.claude-sonnet-4-6")
```

> [tab] HuggingFace
>
> 👉 Read the [HuggingFace chat model integration docs](../chat/huggingface.md)
>
**pip**

```bash
> pip install -U "langchain[huggingface]"
```
>
**uv**

```bash
> uv add "langchain[huggingface]"
```
>
**init_chat_model**

```python
> import os
> from langchain.chat_models import init_chat_model
>
> os.environ["HUGGINGFACEHUB_API_TOKEN"] = "hf_..."
>
> model = init_chat_model(
>     "microsoft/Phi-3-mini-4k-instruct",
>     model_provider="huggingface",
>     temperature=0.7,
>     max_tokens=1024,
> )
```
>
**Model Class**

```python
> import os
> from langchain_huggingface import ChatHuggingFace, HuggingFaceEndpoint
>
> os.environ["HUGGINGFACEHUB_API_TOKEN"] = "hf_..."
>
> llm = HuggingFaceEndpoint(
>     repo_id="microsoft/Phi-3-mini-4k-instruct",
>     temperature=0.7,
>     max_length=1024,
> )
> model = ChatHuggingFace(llm=llm)
```

> [tab] OpenRouter
>
> 👉 Read the [OpenRouter chat model integration docs](../chat/openrouter.md)
>
**pip**

```bash
> pip install -U "langchain-openrouter"
```
>
**uv**

```bash
> uv add "langchain-openrouter"
```
>
**init_chat_model**

```python
> import os
> from langchain.chat_models import init_chat_model
>
> os.environ["OPENROUTER_API_KEY"] = "sk-..."
>
> model = init_chat_model(
>     "auto",
>     model_provider="openrouter",
> )
```
>
**Model Class**

```python
> import os
> from langchain_openrouter import ChatOpenRouter
>
> os.environ["OPENROUTER_API_KEY"] = "sk-..."
>
> model = ChatOpenRouter(model="auto")
```

> [tab] Vercel AI Gateway
>
> 👉 Read the [Vercel AI Gateway chat model integration docs](../chat/vercel-ai-gateway.md)
>
**pip**

```bash
> pip install -U "langchain[openai]"
```
>
**uv**

```bash
> uv add "langchain[openai]"
```
>
**init_chat_model**

```python
> import os
> from langchain.chat_models import init_chat_model
>
> os.environ["AI_GATEWAY_API_KEY"] = "vck_..."
>
> model = init_chat_model(
>     "openai:anthropic/claude-sonnet-4-6",
>     base_url="https://ai-gateway.vercel.sh/v1",
>     api_key=os.environ["AI_GATEWAY_API_KEY"],
> )
```
>
**Model Class**

```python
> import os
> from langchain_openai import ChatOpenAI
>
> os.environ["AI_GATEWAY_API_KEY"] = "vck_..."
>
> model = ChatOpenAI(
>     model="anthropic/claude-sonnet-4-6",
>     base_url="https://ai-gateway.vercel.sh/v1",
>     api_key=os.environ["AI_GATEWAY_API_KEY"],
> )
```

```python
if not os.environ.get("OPENAI_API_KEY"):
    os.environ["OPENAI_API_KEY"] = getpass.getpass("OPENAI_API_KEY:\n")
```

```python
from langchain.chat_models import init_chat_model

model = init_chat_model(model="gpt-6.1-sol", model_provider="openai", temperature=0)
```

We will need to install langgraph:

```python
pip install -qU langgraph
```

```python
from langchain_tavily import TavilySearch
from langchain.agents import create_agent

# Initialize Tavily Search Tool
tavily_search_tool = TavilySearch(
    max_results=5,
    topic="general",
)

agent = create_agent(model, [tavily_search_tool])

user_input = "What nation hosted the Euro 2024? Include only wikipedia sources."

for step in agent.stream(
    {"messages": user_input},
    stream_mode="values",
):
    step["messages"][-1].pretty_print()
```

```text
================================ Human Message =================================

What nation hosted the Euro 2024? Include only wikipedia sources.
================================== Ai Message ==================================
Tool Calls:
  tavily_search (call_yxmR4K2uadsQ8LKoyi8JyoLD)
 Call ID: call_yxmR4K2uadsQ8LKoyi8JyoLD
  Args:
    query: Euro 2024 host nation
    include_domains: ['wikipedia.org']
================================= Tool Message =================================
Name: tavily_search

{"query": "Euro 2024 host nation", "follow_up_questions": null, "answer": null, "images": [], "results": [{"title": "UEFA Euro 2024 - Wikipedia", "url": "https://en.wikipedia.org/wiki/UEFA_Euro_2024", "content": "Tournament details Host country Germany Dates 14 June – 14 July Teams 24 Venue(s) 10 (in 10 host cities) Final positions Champions Spain (4th title) Runners-up England Tournament statistics Matches played 51 Goals scored 117 (2.29 per match) Attendance 2,681,288 (52,574 per match) Top scorer(s) Harry Kane Georges Mikautadze Jamal Musiala Cody Gakpo Ivan Schranz Dani Olmo (3 goals each) Best player(s) Rodri Best young player Lamine Yamal ← 2020 2028 → The 2024 UEFA European Football Championship, commonly referred to as UEFA Euro 2024 (stylised as UEFA EURO 2024) or simply Euro 2024, was the 17th UEFA European Championship, the quadrennial international football championship organised by UEFA for the European men's national teams of their member associations. Germany hosted the tournament, which took place from 14 June to 14 July 2024. The tournament involved 24 teams, with Georgia making their European Championship debut. [4] Host nation Germany were eliminated by Spain in the quarter-finals; Spain went on to win the tournament for a record fourth time after defeating England 2–1 in the final.", "score": 0.9104262, "raw_content": null}, {"title": "UEFA Euro 2024 - Simple English Wikipedia, the free encyclopedia", "url": "https://simple.wikipedia.org/wiki/UEFA_Euro_2024", "content": "The 2024 UEFA European Football Championship, also known as UEFA Euro 2024 or simply Euro 2024, was the 17th edition of the UEFA European Championship. Germany was hosting the tournament. ... The UEFA Executive Committee voted for the host in a secret ballot, with only a simple majority (more than half of the valid votes) required to determine", "score": 0.81418616, "raw_content": null}, {"title": "Championnat d'Europe de football 2024 — Wikipédia", "url": "https://fr.wikipedia.org/wiki/Championnat_d'Europe_de_football_2024", "content": "Le Championnat d'Europe de l'UEFA de football 2024 est la 17 e édition du Championnat d'Europe de football, communément abrégé en Euro 2024, compétition organisée par l'UEFA et rassemblant les meilleures équipes nationales masculines européennes. L'Allemagne est désignée pays organisateur de la compétition le 27 septembre 2018. C'est la troisième fois que des matches du Championnat", "score": 0.8055255, "raw_content": null}, {"title": "UEFA Euro 2024 bids - Wikipedia", "url": "https://en.wikipedia.org/wiki/UEFA_Euro_2024_bids", "content": "The bidding process of UEFA Euro 2024 ended on 27 September 2018 in Nyon, Switzerland, when Germany was announced to be the host. [1] Two bids came before the deadline, 3 March 2017, which were Germany and Turkey as single bids. ... Press agencies revealed on 24 October 2013, that the European football governing body UEFA would have decided on", "score": 0.7882741, "raw_content": null}, {"title": "2024 UEFA European Under-19 Championship - Wikipedia", "url": "https://en.wikipedia.org/wiki/2024_UEFA_European_Under-19_Championship", "content": "The 2024 UEFA European Under-19 Championship (also known as UEFA Under-19 Euro 2024) was the 21st edition of the UEFA European Under-19 Championship (71st edition if the Under-18 and Junior eras are included), the annual international youth football championship organised by UEFA for the men's under-19 national teams of Europe. Northern Ireland hosted the tournament from 15 to 28 July 2024.", "score": 0.7783298, "raw_content": null}], "response_time": 1.67}
================================== Ai Message ==================================

The nation that hosted Euro 2024 was Germany. You can find more information on the [Wikipedia page for UEFA Euro 2024](https://en.wikipedia.org/wiki/UEFA_Euro_2024).
```

***

## API reference

For detailed documentation of all Tavily Search API features and configurations head to the API reference: [docs.tavily.com/documentation/api-reference/endpoint/search](https://docs.tavily.com/documentation/api-reference/endpoint/search)

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/tools/tavily_search.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
