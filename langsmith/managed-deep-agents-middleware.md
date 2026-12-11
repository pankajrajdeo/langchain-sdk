---
title: "Add custom middleware to Managed Agents"
description: "Add built-in or custom middleware to a managed agent."
source: "https://docs.langchain.com/langsmith/managed-deep-agents-middleware"
category: "docs"
tags: [docs, langsmith, managed-deep-agents-middleware]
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

# Add custom middleware to Managed Agents

> Add built-in or custom middleware to a managed agent.

Middleware adds behavior around model calls, tool calls, and the agent lifecycle. Like [custom tools](python/managed-agents-tools.md), LangSmith Managed Agents does not discover middleware automatically. Import it and pass it to the agent definition.

> [!NOTE]
>
> LangSmith Managed Agents is in [beta](release-stages.md) on [LangSmith Cloud](cloud.md), [Bring Your Own Cloud (BYOC)](byoc.md), and [self-hosted LangSmith v0.18 or later](python/managed-agents-deploy.md#select-a-self-hosted-instance). Use Managed Agents CLI and SDK v0.10 or later for BYOC and v0.11 or later for self-hosted.

Put custom middleware under `middleware/`, import it into the agent entry, and pass it to the agent definition:

```text
my-agent/
  agent.py
  middleware/
    audit.py
```

For the full project layout, see [Project structure](python/managed-agents-project-structure.md).

The managed runtime still owns `backend`, `store`, `checkpointer`, `memory`, `skills`, and the system prompt. Middleware should focus on agent behavior around model calls, tool calls, and lifecycle hooks.

## Add middleware

Use middleware to redact PII, enforce call limits, retry failures, fall back between models, select models dynamically, or log and inspect tool calls.

**1. Use prebuilt middleware**

You can use LangChain [prebuilt middleware](../langchain/middleware/built-in.md) directly in the agent definition:

**agent.py**

```python
from langchain.agents.middleware import ModelCallLimitMiddleware, PIIMiddleware
from managed_deepagents import define_deep_agent

agent = define_deep_agent(
    name="support-agent",
    model="openai:gpt-6.1-sol",
    middleware=[
        PIIMiddleware("email", strategy="redact", apply_to_input=True),
        ModelCallLimitMiddleware(run_limit=50),
    ],
)
```

**2. Define custom middleware (Optional)**

For a more advanced option, define [custom middleware](../langchain/middleware/custom.md) in a local module.

> [!NOTE]
>
> Middleware is a shared LangChain primitive. LangSmith Managed Agents always invokes the agent with `ainvoke` and `astream`, so custom middleware must use async hooks. Synchronous hooks remain available when you call [Deep Agents](../deepagents/overview.md) with `invoke` or `stream`.

**middleware/audit.py**

```python
from collections.abc import Awaitable, Callable

from langchain.agents.middleware import wrap_tool_call
from langchain.messages import ToolMessage
from langchain.tools.tool_node import ToolCallRequest
from langgraph.types import Command

@wrap_tool_call
async def log_tool_calls(
    request: ToolCallRequest,
    handler: Callable[[ToolCallRequest], Awaitable[ToolMessage | Command]],
) -> ToolMessage | Command:
    print(f"Calling tool: {request.tool_call['name']}")
    result = await handler(request)
    print(f"Finished tool: {request.tool_call['name']}")
    return result
```

Import the middleware into the project-root agent entry and pass it in the `middleware` list:

**agent.py**

```python
from managed_deepagents import define_deep_agent

from middleware.audit import log_tool_calls

agent = define_deep_agent(
    name="support-agent",
    model="openai:gpt-6.1-sol",
    middleware=[log_tool_calls],
)
```

Your middleware imports should work the same way they do in a normal local Python project.

## Use runtime context

Middleware can read per-run context through the normal LangChain runtime APIs. Use context for user IDs, organization IDs, feature flags, request metadata, or credentials that should not be part of the model prompt by default.

For examples, see [Custom middleware](../langchain/middleware/custom.md).

For the caller, channel, and sandbox fields that LangSmith Managed Agents adds, see [Runtime](python/managed-agents-runtime.md).

To read or write files in the thread's sandbox from a middleware hook, use `runtime.backend`. See [Read and write sandbox files from code](python/managed-agents-sandboxes.md#read-and-write-sandbox-files-from-code).

## Deployment

`mda dev` and `mda deploy` copy project files into the compiled build, including modules under `middleware/`. Middleware is not synced to Context Hub; it ships with the agent code.

## When to use middleware

| Concept | Kind | How it reaches the agent |
| - | - | - |
| **Middleware** | Application code | Import and pass in the agent definition |
| **[Custom tools](python/managed-agents-tools.md)** | Application code | Import and pass in the agent definition |
| **[Instructions](python/managed-agents-instructions.md)** | Managed context | Always-on system prompt |

For more information, see [Project structure](python/managed-agents-project-structure.md).

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-middleware.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
