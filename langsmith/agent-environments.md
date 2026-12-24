---
title: "Agent environments"
description: "How an agent's environments divide its traces, how to select one, and which parts of the set are fixed."
source: "https://docs.langchain.com/langsmith/agent-environments"
category: "docs"
tags: [docs, langsmith, agent-environments]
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

# Agent environments

> How an agent's environments divide its traces, how to select one, and which parts of the set are fixed.

An *environment* records where an agent was running when it produced a trace. Every trace an [agent](agent-registry.md#agent) records lands in exactly one of its environments, which are drawn from a fixed set of four.

Because the environment travels with the trace, where the agent was running is a property of the trace itself.

## Environment names

The four environments are fixed, and custom names are not supported. The environment switcher lists them most production-like first:

* **Production**
* **Staging**
* **Development**
* **Local**

How many of the four an agent has depends on [how it was created](create-an-agent.md). An agent [built in LangSmith Studio](build-an-agent.md) starts with **Production** alone, and each of the others appears the first time a trace is addressed to it. An agent created any other way starts with all four.

LangSmith keeps each environment's traces separate. You can also [scope LLM Gateway policies by environment](llm-gateway-spend-policies.md#target-agents-and-environments). An environment does not change how an agent is instrumented, and the same build can report into a different environment by changing its [agent addressing](log-traces-to-agent.md).

## Select an environment

Wherever LangSmith needs one environment instead of all of them, it uses the same control: a button showing the current environment, which opens the list. It lists the agent's environments in the order above.

The environment selected when you arrive depends on the section:

* **Studio and alerts**: **Production**.
* **Monitoring and Deployments**: The environment you last used for the agent, or **Production** when there is none.
* **Tracing**: The environment you last used for the agent, then **Local**, then the first environment the agent has.

On Deployments, **Local** does not display, and the list adds a **Preview** entry when preview builds are turned on and the agent has previews.

The list holds only the environments that exist for the agent.

This control drives environment selection on Tracing, Monitoring, alerts, [Engine](engine.md), Studio, and Deployments. [Evaluators](evaluators.md) and [Insights](insights.md) also scope to a single environment, but they do it without this dropdown.

## See also

* [Agent Registry](agent-registry.md)
* [Log traces to an agent](log-traces-to-agent.md)
* [Configure legacy integrations](create-an-agent.md#use-an-environment-project)
* [Observability concepts](observability-concepts.md)

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/agent-environments.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
