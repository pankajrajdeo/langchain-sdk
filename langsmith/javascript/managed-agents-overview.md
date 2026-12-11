---
title: "Managed Agents"
description: "Build agents in Studio or in code while LangSmith runs the harness and runtime."
source: "https://docs.langchain.com/langsmith/javascript/managed-agents-overview"
category: "docs"
tags: [docs, langsmith, javascript, managed-agents-overview]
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

# Managed Agents

> Build agents in Studio or in code while LangSmith runs the harness and runtime.

LangSmith Managed Agents is the simplest way to build and deploy production agents on LangSmith. You focus on what your agent does. LangSmith runs it. There are no servers to run and no infrastructure to wire together.

> [!NOTE]
>
> LangSmith Managed Agents is in [beta](../release-stages.md) on [LangSmith Cloud](../cloud.md), [Bring Your Own Cloud (BYOC)](../byoc.md), and [self-hosted LangSmith v0.18 or later](managed-agents-deploy.md#select-a-self-hosted-instance). Use Managed Agents CLI and SDK v0.10 or later for BYOC and v0.11 or later for self-hosted.

Choose how you build:

* **[Studio](../build-an-agent.md)** (default): Describe the agent in the UI. [LangSmith Chat](../chat.md) drafts its configuration. You review each step, save, and test without a local project.
* **[Code](managed-agents-quickstart.md)**: Define the agent as a project of files and deploy with the [`mda` CLI](managed-agents-cli.md). Use this when you need custom tools, middleware, or other capabilities that are only available in code.

Either path produces a regular [agent](../agent-registry.md#agent). Its traces, dashboards, and evaluators behave the same. LangSmith provides everything underneath:

* **The Deep Agents harness**: The agent loop that plans, calls tools, manages a filesystem, and delegates to subagents. See [Deep Agents](../../javascript/deepagents/overview.md).
* **A managed runtime**: Every deployment runs on [LangSmith Agent Server](../agent-server.md). You get the Agent Server API, threads, runs, streaming, and the [MCP endpoint](managed-agents-mcp-endpoint.md) without operating the server yourself.
* **Proactive runs**: [Memory](managed-agents-memory.md), [channels](managed-agents-channels.md), and [schedules](managed-agents-schedules.md) keep an agent useful between conversations. Schedules run digests, reminders, and check-ins without a user message.
* **Evals**: Opt-in [Harbor](https://www.harborframework.com/docs/tasks) tasks that test the agent. `mda evals init` sets up the workspace; results can record to LangSmith. See [Evals](managed-agents-evals.md).

![Your agent definition runs inside the Deep Agents harness, within a managed runtime that includes Agent Server, channels, memory, sandboxes, schedules, and connections. LangSmith adds traces, evals, and Engine.](https://mintcdn.com/langchain-5e9cc07a/thS4HkS_3Rt77iD3/images/managed-agents-overview-light.png?fit=max\&auto=format\&n=thS4HkS_3Rt77iD3\&q=85\&s=f45bd09f40c3d0b79ede5953a968c72d)

> [!TIP]
>
> The [`langchain-managed-deep-agents`](https://github.com/langchain-ai/langchain-skills/tree/main/skills/langchain-managed-deep-agents) skill helps your coding agent build, test, and deploy Managed Agents with the mda CLI. To install it, see [LangSmith skills](../skills.md).

## Get started with Studio

Start in Studio when you want a working agent without writing code. Describe what the agent should do, review the draft configuration, and test it in place.

For the full procedure, see [Get started with Studio](../build-an-agent.md).

## Get started locally

A code-defined managed agent is a project folder that contains the business logic for its behavior:

When you upload this folder with the `mda` CLI, it runs on managed LangSmith infrastructure. You provide the business logic. LangSmith Managed Agents provides the agent harness and production infrastructure.

To get started in code, see [Get started locally](managed-agents-quickstart.md).

## Core capabilities

Each part of a code-defined agent maps to a file or directory. Add the ones your agent needs:

| Capability | Path | Description |
| - | - | - |
| [Model and configuration](managed-agents-agent-definition.md) | `agent.ts` | The model and core options. Required. |
| [Instructions](managed-agents-instructions.md) | `instructions.md` | The system prompt that defines how the agent behaves. |
| [Skills](managed-agents-skills.md) | `skills/` | Task-specific playbooks the agent loads when they are relevant. |
| [Tools](managed-agents-tools.md) | `tools/` | Functions the agent calls to run your application logic or reach external services. |
| [MCP connectors](managed-agents-mcp-connectors.md) | `tools/mcp.ts` | Remote MCP servers that provide tools to the agent. |
| [Middleware](managed-agents-middleware.md) | `middleware/` | Custom logic that runs around model and tool calls. |
| [Sandbox](managed-agents-sandboxes.md) | `sandbox/` | An isolated filesystem and shell for running agent-written code. |
| [Memory](managed-agents-memory.md) | `memory.ts` | Preferences and knowledge that persist across threads. |
| [Identity](managed-agents-identity.md) | `identity.ts` | Per-caller private threads, memory, and credentials for multi-user deployments. |
| [Channels](managed-agents-channels.md) | `channels/` | Connections to messaging services, such as Slack, that start runs and receive responses. |
| [Schedules](managed-agents-schedules.md) | `schedules/` | Managed cron schedules that run the agent on a recurring basis. |
| [Evals](managed-agents-evals.md) | `evals/` | Harbor tasks that test the agent. |

For the full layout, see [Project structure](managed-agents-project-structure.md). Instructions, skills, and optional durable memory are stored in [Context Hub](managed-agents-context-hub.md).

## Relationship to Deep Agents

LangSmith Managed Agents runs the open source [Deep Agents](../../javascript/deepagents/overview.md) harness rather than a second framework. The agent loop, filesystem tools, subagents, and skills are the same, so there is no second API to learn and an agent you already built keeps working.

Managed Agents adds the layer around the agent. The sandbox, durable memory, channels, and schedules above are declarations in a project file rather than services you build and operate. [Connections](managed-agents-connections.md) run OAuth, so end users authorize their own accounts instead of you provisioning credentials for each one. LangSmith hosts the result on [Agent Server](../agent-server.md). In the code, the difference is narrower: who compiles the agent.

* [createDeepAgent](https://reference.langchain.com/javascript/deepagents/agent/createDeepAgent) returns a compiled agent. You run it, and you own the backend, store, checkpointer, and server around it.
* `defineDeepAgent` returns a definition. The `mda` CLI hands it to the managed runtime, which supplies those pieces along with memory, skills, and the system prompt, then compiles the agent with [createDeepAgent](https://reference.langchain.com/javascript/deepagents/agent/createDeepAgent).

So `defineDeepAgent` takes the same options minus the managed ones, plus a required static `name`. Every `define*` function works this way: declare what the agent needs, and leave the lifecycle to the runtime.

Start with Managed Agents to run production agents without managing infrastructure. For maximum flexibility with the same Deep Agents harness, use the [Deep Agents SDK](../../javascript/deepagents/overview.md#self-host-with-the-sdk) and host agents yourself, or run a custom [Agent Server](../agent-server.md). For a side-by-side comparison and steps to convert an agent you already built, see [Move from Deep Agents](managed-agents-migrate.md).

## Next steps

> [card] [Get started with Studio](../build-an-agent.md)
>
> Describe an agent in Studio and let LangSmith Chat draft its configuration.

> [card] [Get started locally](managed-agents-quickstart.md)
>
> Create and deploy your first code-defined agent with the `mda` CLI.

> [card] [Patterns](managed-agents-patterns.md)
>
> Combine memory, schedules, Slack channels, and async subagents into working agents.

> [card] [Design agent template](managed-agents-design-agent.md)
>
> Deploy LangChain's open-source design agent to Slack.

> [card] [Persistent Agent template](https://github.com/langchain-samples/Persistent-Agent)
>
> Deploy the open-source persistent agent: memory-backed goals, Slack watching, overnight dreaming, and background subagents.

> [card] [Evals](managed-agents-evals.md)
>
> Develop Harbor evals with a coding agent and the langchain-eval-engineering skill.

> [card] [Agent Server](../agent-server.md)
>
> Explore the runtime that hosts LangSmith Managed Agents deployments.

> [card] [MCP endpoint](managed-agents-mcp-endpoint.md)
>
> Call a deployed agent as a tool from Claude Code or another MCP client.

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-overview.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
