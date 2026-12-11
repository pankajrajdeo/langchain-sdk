---
title: "Add custom middleware to Managed Agents"
description: "Add built-in or custom middleware to a managed agent."
source: "https://docs.langchain.com/langsmith/javascript/managed-agents-middleware"
category: "docs"
tags: [docs, langsmith, javascript, managed-agents-middleware]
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

Middleware adds behavior around model calls, tool calls, and the agent lifecycle. Like [custom tools](managed-agents-tools.md), LangSmith Managed Agents does not discover middleware automatically. Import it and pass it to the agent definition.

> [!NOTE]
>
> LangSmith Managed Agents is in [beta](../release-stages.md) on [LangSmith Cloud](../cloud.md), [Bring Your Own Cloud (BYOC)](../byoc.md), and [self-hosted LangSmith v0.18 or later](managed-agents-deploy.md#select-a-self-hosted-instance). Use Managed Agents CLI and SDK v0.10 or later for BYOC and v0.11 or later for self-hosted.

Put custom middleware under `middleware/`, import it into the agent entry, and pass it to the agent definition:

```text
my-agent/
  agent.ts
  middleware/
    audit.ts
```

For the full project layout, see [Project structure](managed-agents-project-structure.md).

The managed runtime still owns `backend`, `store`, `checkpointer`, `memory`, `skills`, and the system prompt. Middleware should focus on agent behavior around model calls, tool calls, and lifecycle hooks.

## Add middleware

Use middleware to redact PII, enforce call limits, retry failures, fall back between models, select models dynamically, or log and inspect tool calls.

**1. Use prebuilt middleware**

You can use LangChain [prebuilt middleware](../../javascript/langchain/middleware/built-in.md) directly in the agent definition:

**agent.ts**

```ts
import { defineDeepAgent } from "managed-deepagents";
import { modelCallLimitMiddleware, piiMiddleware } from "langchain";

export const agent = defineDeepAgent({
  name: "support-agent",
  model: "openai:gpt-6.1-sol",
  middleware: [
    piiMiddleware("email", { strategy: "redact", applyToInput: true }),
    modelCallLimitMiddleware({ runLimit: 50 }),
  ],
});
```

**2. Define custom middleware (Optional)**

For a more advanced option, define [custom middleware](../../javascript/langchain/middleware/custom.md) in a local module.

**middleware/audit.ts**

```ts
import { createMiddleware } from "langchain";

export const logToolCalls = createMiddleware({
  name: "LogToolCalls",
  wrapToolCall: async (request, handler) => {
    console.log(`Calling tool: ${request.toolCall.name}`);
    const result = await handler(request);
    console.log(`Finished tool: ${request.toolCall.name}`);
    return result;
  },
});
```

Import the middleware into the project-root agent entry and pass it in the `middleware` list:

**agent.ts**

```ts
import { defineDeepAgent } from "managed-deepagents";

import { logToolCalls } from "./middleware/audit";

export const agent = defineDeepAgent({
  name: "support-agent",
  model: "openai:gpt-6.1-sol",
  middleware: [logToolCalls],
});
```

Your middleware imports should work the same way they do in a normal local TypeScript project.

## Use runtime context

Middleware can read per-run context through the normal LangChain runtime APIs. Use context for user IDs, organization IDs, feature flags, request metadata, or credentials that should not be part of the model prompt by default.

For examples, see [Custom middleware](../../javascript/langchain/middleware/custom.md).

For the caller, channel, and sandbox fields that LangSmith Managed Agents adds, see [Runtime](managed-agents-runtime.md).

To read or write files in the thread's sandbox from a middleware hook, use `runtime.backend`. See [Read and write sandbox files from code](managed-agents-sandboxes.md#read-and-write-sandbox-files-from-code).

## Deployment

`mda dev` and `mda deploy` copy project files into the compiled build, including modules under `middleware/`. Middleware is not synced to Context Hub; it ships with the agent code.

## When to use middleware

| Concept | Kind | How it reaches the agent |
| - | - | - |
| **Middleware** | Application code | Import and pass in the agent definition |
| **[Custom tools](managed-agents-tools.md)** | Application code | Import and pass in the agent definition |
| **[Instructions](managed-agents-instructions.md)** | Managed context | Always-on system prompt |

For more information, see [Project structure](managed-agents-project-structure.md).

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-middleware.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
