---
title: "LangSmith sandbox integration"
description: "Integrate with the LangSmithSandbox type using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/sandboxes/langsmith"
category: "docs"
tags: [docs, integrations, sandboxes, langsmith]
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

# LangSmith sandbox integration

> Integrate with the LangSmithSandbox type using LangChain Python.

LangSmith sandboxes are sandbox environments that LangChain manages for you, so there is no separate provider account, billing, or infrastructure to set up. They are the zero-setup default for running agent code, while third-party providers such as AgentCore, Daytona, E2B, Modal, Runloop, and Vercel remain available when you want to bring your own. Because they are part of the LangChain platform, you manage them alongside your other LangSmith resources. For setup, snapshots, service URLs, and the auth proxy, see the [LangSmith Sandboxes docs](../../langsmith/sandboxes.md).

## Installation

**pip**

```bash
pip install langsmith deepagents
```

**uv**

```bash
uv add langsmith deepagents
```

> [!NOTE]
>
> The LangSmith sandbox examples on this page require `langsmith>=0.18.0` (Python) or `langsmith>=0.16.0` (TypeScript). To upgrade an existing installation, run `pip install -U langsmith` or `npm install langsmith@latest`. If your code uses `SandboxClient`, see [Migrate from `SandboxClient`](../../langsmith/sandbox-sdk.md#migrate-from-sandboxclient).

## Set your API key

```bash
export LANGSMITH_API_KEY="<your-api-key>"
```

`Sandboxes()` reads this key from the environment, so no further configuration is required.

## Create a sandbox backend

Create a LangSmith sandbox with `Sandboxes`, then wrap it in [LangSmithSandbox](https://reference.langchain.com/python/deepagents/backends/langsmith/LangSmithSandbox) to run it as a [Deep Agents backend](../../deepagents/backends.md).

```python
from deepagents.backends.langsmith import LangSmithSandbox
from langsmith.sandbox import Sandboxes

sandboxes = Sandboxes()
ls_sandbox = sandboxes.create_sandbox()
backend = LangSmithSandbox(sandbox=ls_sandbox)

result = backend.execute("echo hello")
print(result.output)

# Delete the sandbox when you are done (see Clean up)
sandboxes.delete_sandbox(ls_sandbox.name)
```

## Use with Deep Agents

Pass the backend to [create\_deep\_agent](https://reference.langchain.com/python/deepagents/graph/create_deep_agent) along with a chat model such as [ChatAnthropic](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic), then invoke the agent. The `try`/`finally` block deletes the sandbox when the try block finishes or an error occurs.

```python
from deepagents import create_deep_agent
from deepagents.backends.langsmith import LangSmithSandbox
from langchain_anthropic import ChatAnthropic
from langsmith.sandbox import Sandboxes

sandboxes = Sandboxes()
ls_sandbox = sandboxes.create_sandbox()
backend = LangSmithSandbox(sandbox=ls_sandbox)

agent = create_deep_agent(
    model=ChatAnthropic(model="claude-sonnet-4-6"),
    system_prompt="You are a coding assistant with sandbox access.",
    backend=backend,
)

try:
    result = agent.invoke(
        {
            "messages": [
                {"role": "user", "content": "Create a hello world Python script and run it"}
            ]
        }
    )
    print(result["messages"][-1].content_blocks)
finally:
    sandboxes.delete_sandbox(ls_sandbox.name)
```

## Clean up

Delete sandboxes when you are done, since they consume resources until deleted.

```python
sandboxes.delete_sandbox(ls_sandbox.name)
```

You can also manage sandbox resources from the [LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=oss-python-integrations-sandboxes-langsmith) under **Sandboxes**.

For more detail, see:

* [Sandboxes in Deep Agents](../../deepagents/sandboxes.md): lifecycle, scoping, and a comparison of sandbox providers.
* [LangSmith Sandboxes](../../langsmith/sandboxes.md): snapshots, service URLs, the auth proxy, and the SDK reference.

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/sandboxes/langsmith.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
