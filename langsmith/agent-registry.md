---
title: "Agent Registry"
description: "What LangSmith Agent Registry is, what an agent is, how environments divide an agent's traces, and how an identifier differs from a display name."
source: "https://docs.langchain.com/langsmith/agent-registry"
category: "docs"
tags: [docs, langsmith, agent-registry]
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

# Agent Registry

> What LangSmith Agent Registry is, what an agent is, how environments divide an agent's traces, and how an identifier differs from a display name.

As an organization builds more agents, it gets harder to know which ones exist and where they run. LangSmith Agent Registry offers a centralized location for registering an agent, providing one place to govern every agent your organization runs, wherever it is hosted. Creating an agent registers it, and you can create one in four ways:

* [Build it in LangSmith Studio](build-an-agent.md).
* [Create it from the **Connect an agent** dialog](create-an-agent.md#name-an-agent-traced-from-outside-langsmith), for an agent that runs outside LangSmith.
* [Create it with an SDK call or API request](create-an-agent.md#create-an-agent-programmatically).
* [Deploy it](deploy-to-agent-environment.md) through LangSmith.

Once an agent exists, you can [send traces](log-traces-to-agent.md) from anywhere it runs, from any framework that can send traces to LangSmith.

Each agent receives a unique [identifier](#identifiers-and-display-names) that LangSmith uses to address its traces.

The rest of LangSmith attaches to these agents. Datasets, evaluators, deployments, traces, and alerts each attach to an agent in Agent Registry:

LangSmith

> [card] [Build](../build-overview.md)

> [card] [Test](evaluation.md)

> [card] [Deploy](deploy-overview.md)

> [card] [Monitor](observability.md)

> [card] [Agent Registry](#agent)

## Agent

An *agent* is an AI system that completes tasks end to end using tools, skills, and subagents. In LangSmith, an agent is also the unit a workspace is organized around. Name it once, and LangSmith records what that agent does under that name, divided across four [environments](agent-environments.md): Production, Staging, Development, and Local. A trace, an alert, an evaluator, and a prebuilt dashboard each belong to one environment of one agent. A [dataset](evaluation-concepts.md#datasets) and a custom dashboard are the exceptions. A dataset attaches to one or more agents and to no environment, and a custom dashboard attaches to an agent rather than to an environment.

Every trace carries its agent and one of that agent's environments, so what produced a trace and where it ran are recorded as it arrives. LangSmith can then act on that context: an alert watches production and stays quiet about local runs, each environment gets its own prebuilt dashboard, and an [Insights](insights.md) report covers the traffic of the environment you run it on.

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Inter, system-ui, sans-serif","lineColor":"#40668D","primaryColor":"#E5F4FF","primaryTextColor":"#030710","primaryBorderColor":"#006DDD","clusterBkg":"transparent"}}}%%
flowchart LR
    WS("<div style='padding:2px 6px'><b>Workspace</b><br/>Holds every agent</div>")
    AG("<div style='padding:2px 6px'><b>Agent</b><br/>What you name</div>")
    EN("<div style='text-align:left;padding:2px 6px'><b>Environment</b><br/>&nbsp;•&nbsp; Production<br/>&nbsp;•&nbsp; Staging<br/>&nbsp;•&nbsp; Development<br/>&nbsp;•&nbsp; Local</div>")
    TR("<div style='padding:2px 6px'><b>Trace</b><br/>Belongs to one<br/>environment</div>")

    WS ==> AG ==> EN ==> TR

    classDef neutral fill:#F2FAFF,stroke:#40668D,stroke-width:2px,color:#2F4B68,rx:10,ry:10
    classDef process fill:#E5F4FF,stroke:#006DDD,stroke-width:2px,color:#030710,rx:10,ry:10
    classDef output fill:#EBD0F0,stroke:#885270,stroke-width:2px,color:#441E33,rx:10,ry:10

    class WS,EN neutral
    class AG process
    class TR output
```

### Environments

An *environment* records where an agent was running when it produced a trace. The names are fixed: Production, Staging, Development, and Local.

For more information, see [Agent environments](agent-environments.md).

### Identifiers and display names

Every agent has two names, and they do different work:

* **Identifier**: Set when the agent is created, and not editable afterwards. Whether you supply it or LangSmith generates it depends on [how the agent was created](create-an-agent.md). LangSmith uses it to address traces, so it stays stable even when the display name changes.
* **Display name**: Shown wherever the agent appears in the UI. For an agent [built in LangSmith Studio](build-an-agent.md), rename it from the **Name** field in its configuration. Renaming does not move existing traces or change where new traces land.

Use the identifier for tracing, not the UUID copied by the **ID** badge on the agent's Overview. If the header shows **Identifier**, open it to copy the identifier for the intended environment.

## Find and govern agents

Once agents are registered, find them and track changes to them from these pages:

* **Find an agent**: The agent switcher moves between the agent list (**All agents**) and a single agent. See [Navigate agents](navigate-agents.md).
* **Audit changes**: [Audit logs](audit-logs.md) record when an agent is created, updated, or deleted, and when an environment is added to it.

## Next steps

> [card] [Environments](agent-environments.md)
>
> The four environments an agent's traces divide into, and how to switch between them.

> [card] [Navigate agents](navigate-agents.md)
>
> The agent switcher, the agent list, and the agent Overview.

> [card] [Log traces to an agent](log-traces-to-agent.md)
>
> How agent addressing sends traces to an agent and an environment, and how to remove conflicting destination settings.

> [card] [Create an agent](create-an-agent.md)
>
> Register an agent before tracing, choose an identifier, and configure its environment.

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/agent-registry.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
