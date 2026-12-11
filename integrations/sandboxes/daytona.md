---
title: "DaytonaSandbox integration"
description: "Integrate with the DaytonaSandbox sandbox backend using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/sandboxes/daytona"
category: "docs"
tags: [docs, integrations, sandboxes, daytona]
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

# DaytonaSandbox integration

> Integrate with the DaytonaSandbox sandbox backend using LangChain Python.

[Daytona](https://daytona.io) provides fast-starting sandbox environments with multi-language support. See the [Daytona docs](https://www.daytona.io/docs) for signup, authentication, and platform details.

## Installation

**pip**

```bash
pip install langchain-daytona
```

**uv**

```bash
uv add langchain-daytona
```

## Create a sandbox backend

In Python, you create the sandbox using the provider SDK, then wrap it with the [deepagents backend](../../deepagents/backends.md).

```python
from daytona import Daytona

from langchain_daytona import DaytonaSandbox

sandbox = Daytona().create()
backend = DaytonaSandbox(sandbox=sandbox)

result = backend.execute("echo hello")
print(result.output)
```

## Use with Deep Agents

```python
from daytona import Daytona
from langchain_anthropic import ChatAnthropic

from deepagents import create_deep_agent
from langchain_daytona import DaytonaSandbox

sandbox = Daytona().create()
backend = DaytonaSandbox(sandbox=sandbox)

agent = create_deep_agent(
    model=ChatAnthropic(model="claude-sonnet-4-6"),
    system_prompt="You are a coding assistant with sandbox access.",
    backend=backend,
)

result = agent.invoke(
    {
        "messages": [
            {"role": "user", "content": "Create a hello world Python script and run it"}
        ]
    }
)
```

## Cleanup

You are responsible for managing the sandbox lifecycle via the Daytona SDK.
When you are done, stop or destroy the sandbox.

See also: [Sandboxes](../../deepagents/sandboxes.md).

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/sandboxes/daytona.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
