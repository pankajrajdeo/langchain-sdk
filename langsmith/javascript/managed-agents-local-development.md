---
title: "Develop locally with LangSmith Studio"
description: "Run and test a LangSmith Managed Agent locally with mda dev and LangSmith Studio."
source: "https://docs.langchain.com/langsmith/javascript/managed-agents-local-development"
category: "docs"
tags: [docs, langsmith, javascript, managed-agents-local-development]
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

# Develop locally with LangSmith Studio

> Run and test a LangSmith Managed Agent locally with mda dev and LangSmith Studio.

`mda dev` compiles a LangSmith Managed Agents project and runs it on a local Agent Server. It opens [LangSmith Studio](../studio.md) so you can interact with the agent and inspect its behavior before deploying.

> [!NOTE]
>
> LangSmith Managed Agents is in [beta](../release-stages.md) on [LangSmith Cloud](../cloud.md), [Bring Your Own Cloud (BYOC)](../byoc.md), and [self-hosted LangSmith v0.18 or later](managed-agents-deploy.md#select-a-self-hosted-instance). Use Managed Agents CLI and SDK v0.10 or later for BYOC and v0.11 or later for self-hosted.

## Start local Studio

Install the project dependencies and add the model provider credentials to `.env`.

From the project root, run:

**npm**

```bash
npx mda dev
```

**pnpm**

```bash
pnpm exec mda dev
```

**bun**

```bash
bunx mda dev
```

The CLI prints the local server and Studio URLs and opens Studio in your browser. Send messages in Studio to inspect model responses, tool calls, state, and interrupts.

`mda dev` watches the project sources. By default, `mda dev` rebuilds and reloads the agent when you edit its source code. Pass --no-reload to disable automatic rebuilds and reloads.

## What `mda dev` does

`mda dev`:

1. Validates the project and compiles it into `.mda/dev`.
2. Copies the project `.env` into the local build and adds local-only identity configuration when needed.
3. Creates a local [Context Hub](managed-agents-context-hub.md) mock for instructions, skills, and memory.
4. Starts the language-specific LangGraph development server.
5. Opens the agent in Studio.

Local development does not create or update a hosted deployment.

## Trace local runs

`mda dev` sends traces to the agent's **Local** environment. The project name is `{name}-local`, taken from the `name` you pass to `define_deep_agent` or `defineDeepAgent`.

LangSmith rejects those traces until the agent record exists. [`mda deploy`](managed-agents-deploy.md) creates that record. `mda dev` alone does not.

Before you rely on local traces, [create the agent](../create-an-agent.md) once with that same identifier in the UI or API, or run `mda deploy` once. Studio chat still works while traces are rejected.

## Configure the local server

| Flag | Use |
| - | - |
| `--port PORT` | Set the local server port. |
| `--hostname HOSTNAME` | Set the hostname on which the server listens. |
| `--no-browser` | Start the server without opening Studio automatically. |
| `--no-reload` | Disable the LangGraph development server's hot reload. |
| `--no-schedules` | Do not create the project's schedules on the local server. |

For all command details, see the [`mda dev` CLI reference](managed-agents-cli.md#develop-locally).

## Understand local behavior

`mda dev` uses local defaults to make testing easier:

* If the agent uses identity, Studio provides a local test user automatically.
* If the configured sandbox is unavailable, the agent uses a temporary local folder instead. The CLI prints the folder path.
* [Schedules](managed-agents-schedules.md) run locally in Python projects. `mda dev` creates a cron job on the local server for each schedule in `schedules/`, so scheduled runs fire as they do on a deployment. Pass `--no-schedules` to stop them while you iterate. The TypeScript dev server does not run schedules: `mda dev` lists each schedule at startup and warns that they are not active locally. See [Test schedules locally](managed-agents-schedules.md#test-schedules-locally).

These defaults differ from a deployed agent. Test identity and sandbox behavior in a development deployment before using the agent in production.

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-local-development.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
