---
title: "Build"
description: "Build agents with LangSmith Managed Agents, Deep Agents, LangChain, and LangGraph."
source: "https://docs.langchain.com/build-overview"
category: "docs"
tags: [docs, build-overview]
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

# Build

> Build agents with LangSmith Managed Agents, Deep Agents, LangChain, and LangGraph.

# Build

The LangChain open source stack provides the building blocks you need to design, test, and ship agents. Each layer is yours to configure: the model, the tools, the context and memory an agent works from, and the harness around the model loop.

## Choose your starting point

LangSmith Managed Agents, Deep Agents, LangChain, and LangGraph share the same open source stack, so choose based on how much control you need. For managed hosting, start with Managed Agents:

> [tab] Python
>
> > [card] [Managed Agents](langsmith/python/managed-agents-overview.md)
> >
> > Build agents in Studio or in code while LangSmith runs the harness and runtime. Start in Studio; use code when you need custom tools, middleware, or other code-only capabilities.
>
> > [card] [Deep Agents](deepagents/overview.md)
> >
> > The same Deep Agents harness with maximum flexibility. Host agents yourself, or run a custom Agent Server when you need more control over the runtime.
>
> > [card] [LangChain](langchain/overview.md)
> >
> > A minimal, configurable agent framework. Compose exactly what you need from models, tools, prompts, and middleware.
>
> > [card] [LangGraph](langgraph/overview.md)
> >
> > Low-level orchestration for stateful, long-running agents: durable execution, streaming, memory, and human-in-the-loop.
>
> > [card] [Prefer no-code?](langsmith/build-an-agent.md)
> >
> > Build managed agents in the Studio UI.

> [tab] TypeScript
>
> > [card] [Managed Agents](langsmith/javascript/managed-agents-overview.md)
> >
> > Build agents in Studio or in code while LangSmith runs the harness and runtime. Start in Studio; use code when you need custom tools, middleware, or other code-only capabilities.
>
> > [card] [Deep Agents](javascript/deepagents/overview.md)
> >
> > The same Deep Agents harness with maximum flexibility. Host agents yourself, or run a custom Agent Server when you need more control over the runtime.
>
> > [card] [LangChain](javascript/langchain/overview.md)
> >
> > A minimal, configurable agent framework. Compose exactly what you need from models, tools, prompts, and middleware.
>
> > [card] [LangGraph](javascript/langgraph/overview.md)
> >
> > Low-level orchestration for stateful, long-running agents: durable execution, streaming, memory, and human-in-the-loop.
>
> > [card] [Prefer no-code?](langsmith/build-an-agent.md)
> >
> > Build managed agents in the Studio UI.

## Use a ready-made agent

> [card] [Design Agent](langsmith/managed-agents-design-agent.md)
>
> Deploy an open source design agent that takes requests and delivers finished files in Slack.

> [card] [Persistent Agent](https://github.com/langchain-samples/Persistent-Agent)
>
> Deploy an open source agent that tracks goals over time and works on them in the background.

## Explore

> [tab] Python
>
> > [card] [Integrations](integrations/providers/overview.md)
> >
> > Connect to model providers, vector stores, retrievers, and other components.
>
> > [card] [Learn](learn.md)
> >
> > Follow tutorials and conceptual guides for common agent patterns and use cases.
>
> > [card] [Reference](reference/overview.md)
> >
> > API references, error codes, release notes, and migration guides.
>
> > [card] [Contribute](contributing/overview.md)
> >
> > Contribute documentation, code, and integrations to the LangChain ecosystem.

> [tab] TypeScript
>
> > [card] [Integrations](javascript/integrations/providers/overview.md)
> >
> > Connect to model providers, vector stores, retrievers, and other components.
>
> > [card] [Learn](javascript/learn.md)
> >
> > Follow tutorials and conceptual guides for common agent patterns and use cases.
>
> > [card] [Reference](javascript/reference/overview.md)
> >
> > API references, error codes, release notes, and migration guides.
>
> > [card] [Contribute](javascript/contributing/overview.md)
> >
> > Contribute documentation, code, and integrations to the LangChain ecosystem.

***

[Connect these docs](use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/build-overview.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
