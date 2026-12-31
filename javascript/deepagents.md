---
title: "Deep Agents overview"
description: "Agent harness for planning, subagents, and file-system context, available as LangSmith Managed Agents or the Deep Agents SDK"
source: "https://docs.langchain.com/oss/javascript/deepagents"
category: "docs"
tags: [docs, javascript, deepagents]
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

# Deep Agents overview

> Agent harness for planning, subagents, and file-system context, available as LangSmith Managed Agents or the Deep Agents SDK

Deep Agents is the [agent harness](concepts/products.md#agent-harnesses-like-the-deep-agents-sdk) for complex, multi-step work. It adds planning, a virtual filesystem for context, subagent spawning, and long-term memory on top of LangChain and LangGraph. On popular benchmarks, Deep Agents is competitive with each frontier model's native harness, often at a lower cost. For results, see [Benchmarks](deepagents/benchmarks.md).

Start with [LangSmith Managed Agents](../langsmith/javascript/managed-agents-overview.md) to run production agents without having to manage infrastructure. Alternatively, for maximum flexibility while using the same Deep Agents harness, use the [Deep Agents SDK](#self-host-with-the-sdk) and host agents yourself, or run a custom [Agent Server](../langsmith/agent-server.md).

> [!TIP]
>
> The [`langchain-build-agent`](https://github.com/langchain-ai/langchain-skills/tree/main/skills/langchain-build-agent) skill helps your coding agent choose between Deep Agents, LangGraph, and LangChain and use their current APIs. To install it, see [LangSmith skills](../langsmith/skills.md).

## Choose how to run Deep Agents

> [card] [LangSmith Managed Agents](../langsmith/javascript/managed-agents-overview.md)
>
> Build deep agents with managed deployment infrastructure for complex, long-running tasks. LangSmith runs the harness, Agent Server, sandboxes, and schedules.

> [card] [Deep Agents SDK](#self-host-with-the-sdk)
>
> The same deep agents harness with maximum flexibility. Host agents yourself, or run a custom Agent Server when you need more control over the runtime.

Deep Agents includes the following capabilities:

* **Take actions in an environment**: Take actions via tools, read and write files, execute code
* **Connect to your data**: Load memories, skills, and domain knowledge at the right moment
* **Manage growing context**: Summarize history and offload large results across long runs
* **Parallelize tasks**: Delegate to general or specialized subagents running in isolated context windows
* **Stay in the loop**: Pause for human approval at critical decision points
* **Improve over time**: Update memory, skills, and prompts based on real usage

Optional capabilities such as [task planning](#task-planning) and [skills](#skills) extend the harness when your use case needs them. See [Core capabilities](#core-capabilities) for a full breakdown of each component.

## Self-host with the SDK

Use the open source SDK when you run the agent in your own process or container, need a custom [backend](deepagents/backends.md), store, or checkpointer, or want an [Agent Server](../langsmith/agent-server.md) you configure yourself. For managed deployment instead, see [LangSmith Managed Agents](../langsmith/javascript/managed-agents-overview.md).

### Try it

### Quickstart

```ts
import * as z from "zod";
// npm install deepagents langchain @langchain/core
import { createDeepAgent } from "deepagents";
import { tool } from "langchain";

const getWeather = tool(({ city }) => `It's always sunny in ${city}!`, {
  name: "get_weather",
  description: "Get the weather for a given city",
  schema: z.object({
    city: z.string(),
  }),
});

const agent = await createDeepAgent({
  tools: [getWeather],
  systemPrompt: "You are a helpful assistant",
});

console.log(
  await agent.invoke({
    messages: [{ role: "user", content: "What's the weather in Tokyo?" }],
  }),
);
```

> [card] [View example trace](https://smith.langchain.com/public/2cfc8282-17c9-46b8-8637-b86037285cfa/r)
>
> Open a public LangSmith run for this example.

See the [Quickstart](deepagents/quickstart.md) and [Customization guide](deepagents/customization.md) to build with the SDK.

> [!TIP]
>
> Trace requests, debug agent behavior, and evaluate outputs with [LangSmith](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=oss-deepagents-overview). Follow the [observability quickstart](../langsmith/observability-quickstart.md) to get set up.

## Core capabilities

![Agent harness capabilities by category](https://mintcdn.com/langchain-5e9cc07a/jtty0O--UJOKG0nK/oss/images/agent_harness_capabilities.svg?fit=max\&auto=format\&n=jtty0O--UJOKG0nK\&q=85\&s=0ff671d72badd0844826660dfcb04391)

Deep Agents is an ["agent harness"](concepts/products.md#agent-harnesses-like-the-deep-agents-sdk). It is the same core tool calling loop as other agent frameworks, but with built-in capabilities that make agents reliable for real tasks:

> [card] [Execution environment](#execution-environment)
>
> Tools, virtual filesystem, optional sandbox, and REPL (interpreter)

> [card] [Context management](#context-management)
>
> Skills, memory, summarization, context offloading, and prompt caching

> [card] [Delegation](#delegation)
>
> Subagent spawning and optional task planning

> [card] [Steering](#steering)
>
> Human-in-the-loop approval and interrupts

[`deepagents`](https://www.npmjs.com/package/deepagents) is a standalone library built on top of [LangChain](langchain.md)'s core building blocks for agents and using [LangGraph](langgraph.md)'s tooling for running agents in production.

[LangChain](langchain.md) is the framework that provides the core building blocks for your agents.
To learn more about the differences between LangChain, LangGraph, and Deep Agents, see [Frameworks, runtimes, and harnesses](concepts/products.md). For a side-by-side comparison with Anthropic's harness, see [Deep Agents vs. Claude Agent SDK](deepagents/comparison.md).

For building custom agents without these built-in capabilities, consider using LangChain's [`createAgent`](langchain/agents.md) or building a custom [LangGraph](langgraph/overview.md) workflow.

## Execution environment

The execution environment is where an agent acts. It has four layers:

* **[Tools](#tools-and-mcp)**: custom functions, APIs, and databases the agent can call
* **[Virtual filesystem](#virtual-filesystem-access)**: file tools backed by pluggable backends
* **[Filesystem permissions](#filesystem-permissions)**: declarative access control over which paths agents can read or write
* **[Code execution](#code-execution)**: sandboxed shell execution and an in-process JavaScript interpreter

**[Streaming](#streaming)** allows you to keep up with everything happening using typed event streams for messages, tools, values, and delegated tasks.

### Tools and MCP

Pass custom functions, LangChain tools, or tools from any [MCP server](deepagents/tools.md#mcp-tools) with the `tools=` parameter. Deep Agents fully support the [Model Context Protocol (MCP)](langchain/mcp.md), letting you connect to databases, APIs, file systems, and more through a standard interface.

For more information on defining custom tools, using MCP servers, and the full list of built-in harness tools, see [Tools](deepagents/tools.md).

### Virtual filesystem access

The harness provides a configurable virtual filesystem which can be backed by different [pluggable backends](deepagents/backends.md): in-memory state, local disk, LangGraph store, composite routing, or a custom backend with [permission rules](deepagents/permissions.md) for read and write access.

The backends support the following file system operations:

| Tool | Description |
| - | - |
| `ls` | List files in a directory with metadata (size, modified time) |
| `read_file` | Read file contents with line numbers (default limit: 1,000 lines in `deepagents>=1.17.2`; 100 lines before that), supports offset/limit for large files. Also supports returning multimodal content blocks for non-text files (images, video, audio, and documents). See supported extensions below. |
| `write_file` | Create new files |
| `edit_file` | Perform exact string replacements in files (with global replace mode) |
| `glob` | Find files matching patterns (e.g., `**/*.py`) |
| `grep` | Search file contents with multiple output modes (files only, content with context, or counts). Supports case-insensitive matching via `ignore_case` (`deepagents>=1.17.3`). |
| `execute` | Run shell commands in the environment (available with [sandbox backends](deepagents/sandboxes.md) only) |

> [accordion] Supported multimodal file extensions
>
> | Type | Extensions |
> | - | - |
> | [Image](langchain/messages.md#multimodal) | `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.heic`, `.heif` |
> | [Video](langchain/messages.md#multimodal) | `.mp4`, `.mpeg`, `.mov`, `.avi`, `.flv`, `.mpg`, `.webm`, `.wmv`, `.3gpp` |
> | [Audio](langchain/messages.md#multimodal) | `.wav`, `.mp3`, `.aiff`, `.aac`, `.ogg`, `.flac` |
> | [File](langchain/messages.md#multimodal) | `.pdf`, `.ppt`, `.pptx` |

> [accordion] Running without the default filesystem tools
>
> To hide the filesystem tools listed above from the model, register a [harness profile](deepagents/profiles.md#harness-profiles) with `excludedTools`:
>
```ts
> import { registerHarnessProfile } from "deepagents";
>
> registerHarnessProfile("anthropic:claude-sonnet-4-6", {
>   excludedTools: [
>     "ls",
>     "read_file",
>     "write_file",
>     "edit_file",
>     "glob",
>     "grep",
>   ],
> });
```
>
> Removing [`FilesystemMiddleware`](https://reference.langchain.com/javascript/deepagents/middleware/createFilesystemMiddleware) itself via `excludedMiddleware` is intentionally rejected—it is required scaffolding in the [Deep Agents stack](deepagents/customization.md#deep-agents-stack). Use `excludedTools` to hide only the model-visible tool surface and leave the middleware in place. To remove the `task` tool, see [Running without subagents](deepagents/subagents.md#running-without-subagents).

The virtual filesystem is used by several other harness capabilities such as skills, memory, code execution, and context management.
You can also use the file system when building custom tools and middleware for Deep Agents.

For more information, see [backends](deepagents/backends.md). To generate a durable repository wiki that agents can read from the filesystem, see [OpenWiki](../openwiki/overview.md).

### Filesystem permissions

The harness supports declarative permission rules that control which files and directories the agent can read or write. Permissions apply to the built-in filesystem tools listed above and are evaluated in declaration order with first-match-wins semantics.

Define permissions by passing a list of rules to `permissions=` when creating the agent. Each rule includes:

* `operations`: `"read"` and/or `"write"`
* `paths`: Glob patterns for files or directories
* `mode`: `"allow"` or `"deny"`

Rules are evaluated top to bottom, and the first matching rule wins. If no rule matches, the operation is allowed.

This model lets you restrict agents to specific directories (for example, `/workspace/`), protect sensitive files such as `.env` or credentials, and give subagents narrower access than the parent agent.

Permissions do not apply to [sandbox backends](deepagents/sandboxes.md), which support arbitrary command execution via the `execute` tool. For custom validation logic, use [backend policy hooks](deepagents/backends.md#add-policy-hooks).

For the full rule structure, examples, and subagent inheritance, see [Permissions](deepagents/permissions.md).

### Code execution

Deep Agents supports code execution in two ways:

* [Sandbox backends](deepagents/sandboxes.md) expose an `execute` tool for shell commands in an isolated environment.
* [Interpreters](deepagents/interpreters.md) add an `eval` tool that runs JavaScript in a scoped QuickJS runtime.

Use sandbox backends when the agent needs to install dependencies, run tests, call CLIs, or work with an operating-system filesystem. Sandbox backends implement the `SandboxBackendProtocolV2`; when detected, the harness adds the `execute` tool to the agent's available tools.

Use interpreters when the agent needs a lightweight programmable layer for loops, batching, deterministic data transformations, or programmatic tool calling. Interpreters do not provide shell access, package installs, or filesystem and network access.

For sandbox setup, providers, and file transfer APIs, see [Sandboxes](deepagents/sandboxes.md). For the QuickJS runtime and programmatic tool calling, see [Interpreters](deepagents/interpreters.md).

### Streaming

[Streaming](deepagents/streaming.md) surfaces agent runs as they happen: state updates after each step, LLM tokens, and custom events. With subgraph streaming turned on, each event also carries a namespace that tells you whether the main agent or a delegated subagent produced it.

## Context management

The context management component controls what the agent knows, how long it can operate within token limits, and what it retains across sessions. It has four layers:

* **[Skills](#skills)**: on-demand domain knowledge loaded progressively from skill files
* **[Memory](#memory)**: persistent instructions and preferences loaded at startup from `AGENTS.md` files
* **[Summarization and context offloading](#summarization-and-context-offloading)**: automatic compression of conversation history and large tool results
* **[Prompt caching](#prompt-caching)**: static prompt sections are cache-eligible to speed up inference and reduce cost on supported models

### Skills

Skills package specialized workflows, domain knowledge, and custom instructions for your deep agent.

Each skill follows the [Agent Skills standard](https://agentskills.io/) and lives in a directory with a `SKILL.md` file. Skills can also include scripts, templates, reference docs, and other supporting resources.

Deep Agents load skills with progressive disclosure: the agent reads `SKILL.md` frontmatter at startup, then reads full skill content only when a task needs it. This keeps startup context compact while still making rich capabilities available on demand.

For more information, see [Skills](deepagents/skills.md).

### Memory

Memory gives your deep agent persistent context across conversations, such as coding style, preferences, conventions, and project guidelines.

Memory uses [`AGENTS.md` files](https://agents.md/) that you pass through the `memory` parameter when creating the agent. Unlike skills, memory files are always loaded, and the content is stored in the configured backend (`StateBackend`, `StoreBackend`, or `FilesystemBackend`).

The agent can also update memory based on interactions and feedback, so preferences and patterns can carry forward without needing to restate them in each thread.

For configuration details and examples, see [Memory](deepagents/customization.md#memory). To generate a repository wiki that coding agents discover through `AGENTS.md`, see [OpenWiki](../openwiki/overview.md).

### Summarization and context offloading

The harness manages context so deep agents can handle long-running work within token limits while keeping the most relevant information in scope.

This context flow has four parts:

* **Input context**: System prompt, memory, skills, and tool prompts define what the agent starts with.
* **Compression**: Built-in offloading and summarization compress conversation history and large intermediate results.
* **Isolation**: Subagents quarantine heavy subtasks and return only final results (see [Delegation](#delegation)).
* **Long-term memory**: Persistent storage in the virtual filesystem carries information across threads.

Together, these mechanisms support multi-step tasks that exceed a single context window while reducing manual context trimming and token usage.

For configuration details, see [Context engineering](deepagents/context-engineering.md). For multimodal inputs and tool outputs, see [Multimodal](deepagents/multimodal.md).

### Prompt caching

For Anthropic and Amazon Bedrock models, `create_deep_agent` automatically applies prompt caching to static sections of the system prompt—the base agent instructions, memory, and skill content that repeat on every turn. This avoids reprocessing the same tokens across calls, reducing both latency and cost on long-running agents.

Prompt caching is enabled by default when the model is a `ChatAnthropic` instance, such as one created from an `anthropic:` model string, or a Bedrock model (Claude or Nova). No configuration is required.

A `langsmith:anthropic/...` model string uses `ChatOpenAI`, so the `ChatAnthropic` caching middleware does not apply. See [Use prompt caching](../langsmith/llm-gateway-api-formats.md#use-prompt-caching) for manual configuration.

For other providers, see [Middleware integrations](integrations/middleware.md) for available provider-specific caching middleware.

## Delegation

The delegation component enables agents to break large problems into smaller, parallelizable units of work. It has two layers:

* **[Task planning](#task-planning)**: an opt-in `write_todos` tool for structured task tracking
* **[Subagents](#subagents)**: ephemeral child agents that handle isolated subtasks

### Task planning

Task planning is an opt-in harness capability that lets agents maintain a structured task list during execution.

Starting in v0.7 task planning is opt-in only. In earlier versions, task planning middleware was included by default.

Planning is often useful for:

* Long or complicated multi-step tasks
* Less capable models that benefit from an explicit accountability tool
* UIs that stream progress from agent state (see [Todo list](deepagents/frontend/todo-list.md))

Pass [`TodoListMiddleware`](https://reference.langchain.com/javascript/langchain/index/todoListMiddleware) to the middleware parameter to give the agent a `write_todos` tool for maintaining a structured task list during execution.

**Google**

```ts
import { createDeepAgent } from "deepagents";
import { todoListMiddleware } from "langchain";

const agent = await createDeepAgent({
  model: "google:gemini-4-hydrogen",
  middleware: [todoListMiddleware()],
});
```

**OpenAI**

```ts
import { createDeepAgent } from "deepagents";
import { todoListMiddleware } from "langchain";

const agent = await createDeepAgent({
  model: "openai:gpt-6.1-sol",
  middleware: [todoListMiddleware()],
});
```

**Anthropic**

```ts
import { createDeepAgent } from "deepagents";
import { todoListMiddleware } from "langchain";

const agent = await createDeepAgent({
  model: "anthropic:claude-sonnet-5",
  middleware: [todoListMiddleware()],
});
```

**OpenRouter**

```ts
import { createDeepAgent } from "deepagents";
import { todoListMiddleware } from "langchain";

const agent = await createDeepAgent({
  model: "openrouter:z-ai/glm-5.2",
  middleware: [todoListMiddleware()],
});
```

**Fireworks**

```ts
import { createDeepAgent } from "deepagents";
import { todoListMiddleware } from "langchain";

const agent = await createDeepAgent({
  model: "fireworks:accounts/fireworks/models/glm-5p2",
  middleware: [todoListMiddleware()],
});
```

**Baseten**

```ts
import { createDeepAgent } from "deepagents";
import { todoListMiddleware } from "langchain";

const agent = await createDeepAgent({
  model: "baseten:zai-org/GLM-5.2",
  middleware: [todoListMiddleware()],
});
```

**Ollama**

```ts
import { createDeepAgent } from "deepagents";
import { todoListMiddleware } from "langchain";

const agent = await createDeepAgent({
  model: "ollama:north-mini-code-1.0",
  middleware: [todoListMiddleware()],
});
```

**Vercel AI Gateway**

```ts
import { ChatOpenAI } from "@langchain/openai";
import { createDeepAgent } from "deepagents";
import { todoListMiddleware } from "langchain";

const gatewayModel = new ChatOpenAI({
  model: "anthropic/claude-sonnet-5",
  apiKey: process.env.AI_GATEWAY_API_KEY,
  configuration: {
    baseURL: "https://ai-gateway.vercel.sh/v1",
  },
});

const agent = await createDeepAgent({
  model: gatewayModel,
  middleware: [todoListMiddleware()],
});
```

Tasks support status tracking (`'pending'`, `'in_progress'`, `'completed'`) and are persisted in agent state. This gives agents a lightweight planning layer for organizing long-running and multi-step work.

For configuration options and behavior details, see [To-do list](langchain/middleware/built-in.md#to-do-list).

### Subagents

The harness includes a built-in `task` tool that lets the main agent create ephemeral subagents for isolated, long-running, multi-step, or parallel tasks.
Two subagent types are available: synchronous subagents (the default) block the supervisor until they return a single report, and [async subagents](deepagents/async-subagents.md) run in parallel and support mid-flight steering via launch, check, update, and cancel tools.

Subagent execution provides:

* **Isolated or inherited context**: By default, each invocation creates a new agent instance with its own context (`mode: "isolated"`). Use `mode: "fork"` to inherit the parent's full conversation history instead. See [Forked subagents](deepagents/subagents.md#forked-subagents).
* **Autonomous execution**: The subagent runs independently until completion.
* **Single handoff**: It returns one final report to the main agent.
* **Configurable strategy**: Use the [default `general-purpose` subagent](deepagents/subagents.md#default-subagent) (enabled by default) or define [custom subagents](deepagents/subagents.md#custom-subagents).
* **Stateless messaging**: Subagents are stateless and cannot send multiple messages back.
* **Context and token efficiency**: Heavy subtask work stays isolated and is compressed into a compact result.

For more information, see [Subagents](deepagents/subagents.md). To remove the `task` tool, see [Running without subagents](deepagents/subagents.md#running-without-subagents).

## Steering

The steering component gives humans control over agent behavior at runtime and sets filesystem permissions for agent work.

### Human-in-the-loop

Deep Agents integrate with LangGraph interrupts so you can pause for approval on sensitive tool calls. Enable this behavior with the `interrupt_on` parameter in `create_deep_agent`.

`interrupt_on` accepts a mapping of tool names to interrupt configurations. For example, `interrupt_on={"edit_file": True}` pauses before every edit, letting you approve the call, add guidance, or modify tool inputs before execution.

This gives you a runtime safety and control layer for destructive operations, expensive API calls, and interactive debugging.

For more information, see [Human-in-the-loop](deepagents/human-in-the-loop.md).

## Get started

> [card] [LangSmith Managed Agents](../langsmith/javascript/managed-agents-overview.md)
>
> Build deep agents with managed deployment infrastructure

> [card] [SDK quickstart](deepagents/quickstart.md)
>
> The same deep agents harness, self-hosted

> [card] [Customization](deepagents/customization.md)
>
> Learn about SDK customization options

> [card] [Code](../deepagents/code/overview.md)
>
> Use Deep Agents Code

> [card] [ACP](deepagents/acp.md)
>
> Use deep agents in code editors with ACP

> [card] [Reference](https://reference.langchain.com/javascript/modules/deepagents.html)
>
> See the `deepagents` API reference

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/deepagents/overview.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
