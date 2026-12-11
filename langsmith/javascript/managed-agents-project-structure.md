---
title: "Managed Agents project structure"
description: "Understand the project layout for LangSmith Managed Agents."
source: "https://docs.langchain.com/langsmith/javascript/managed-agents-project-structure"
category: "docs"
tags: [docs, langsmith, javascript, managed-agents-project-structure]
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

# Managed Agents project structure

> Understand the project layout for LangSmith Managed Agents.

A Managed Agents project is a normal TypeScript package with one required root agent entry. Other paths are either ordinary modules you import, or files and directories that Managed Agents discovers to enable managed capabilities.

> [!NOTE]
>
> LangSmith Managed Agents is in [beta](../release-stages.md) on [LangSmith Cloud](../cloud.md), [Bring Your Own Cloud (BYOC)](../byoc.md), and [self-hosted LangSmith v0.18 or later](managed-agents-deploy.md#select-a-self-hosted-instance). Use Managed Agents CLI and SDK v0.10 or later for BYOC and v0.11 or later for self-hosted.

## Project layout

**Project layout**

```text
my-agent/
├── agent.ts | agent.tsx            # Core agent definition

├── instructions.md                 # Managed context
├── skills/
│   └── <name>/
│       └── SKILL.md

├── tools/                          # Application code
│   └── mcp.ts                      # MCP server declaration
├── middleware/

├── channels/                       # Managed configuration
│   └── <name>.ts
├── schedules/
│   └── <name>.ts
├── sandbox/
│   └── index.ts
├── identity.ts
├── memory.ts

├── package.json                    # Dependencies
├── .env                            # Local and deploy secrets

└── evals/                          # Harbor workspace
    ├── harbor-job.json
    └── <task>/                     # Harbor task
        ├── Task.md
        ├── instruction.md
        ├── environment/
        └── tests/
```

The only required file is `agent.ts` or `agent.tsx` at the project root containing the [agent definition](managed-agents-agent-definition.md) as a named `agent`. It must export a named `agent` created with `defineDeepAgent`. Use only one agent entry in a project.

The layout above shows the common `.ts` names. TypeScript managed declarations also accept the supported `.tsx`, `.mts`, or `.cts` variants.

## How LangSmith Managed Agents handles project files

* **Managed context**: [`instructions.md`](managed-agents-instructions.md) defines the system prompt. Each directory under [`skills/`](managed-agents-skills.md) contains task-specific instructions, such as a `SKILL.md` and any supporting files. Managed Agents syncs both `instructions.md` and `skills/` to [Context Hub](managed-agents-context-hub.md). Optional [durable memory](managed-agents-memory.md) is also backed by Context Hub.

* **Application code**: Files under [`tools/`](managed-agents-tools.md) and [`middleware/`](managed-agents-middleware.md) are ordinary project modules. Import them from the agent entry.

* **Managed configuration**: Certain paths enable capabilities when present. For `channels/` and `schedules/`, only direct children are managed declarations; nested modules are not.

  | Path | Enables |
  | - | - |
  | `identity.ts` | [Caller authentication](managed-agents-identity.md) |
  | `memory.ts` | [Durable memory](managed-agents-memory.md) |
  | `channels/<name>.ts` | [Messaging channels](managed-agents-channels.md) |
  | `tools/mcp.ts` | [MCP connectors](managed-agents-mcp-connectors.md) |
  | `schedules/<name>.ts` | [Cron schedules](managed-agents-schedules.md) |
  | `sandbox/index.ts` | [Sandbox filesystem and shell](managed-agents-sandboxes.md) |

  `tools/` holds ordinary modules with one exception. `tools/mcp.ts` is a managed declaration and exports a named `mcp`. Every other module under `tools/` is application code you import.

* **Dependencies and secrets**: Declare dependencies in `package.json`. Managed Agents loads `.env` locally and forwards non-reserved values as deployment secrets. Reserved platform variables and `.env` files are not included in the build archive. For more information, see [Deploy a Managed Agent](managed-agents-deploy.md).

* **Evals**: Managed Agents [evals](managed-agents-evals.md) are Harbor evals. Run `mda evals init -i` and develop tasks with a coding agent and the `langchain-eval-engineering` skill. Generated runtime files stay under `.mda/evals/` and are not included in the deployed agent build.

## Share code from outside the project

The build copies only the project directory. To use a package from a sibling directory, declare it as a local dependency:

**npm**

```bash
npm install ../shared
```

**pnpm**

```bash
pnpm add ../shared
```

```ts
import { helper } from "@acme/shared";
```

Put the shared code in its own package. Its `package.json` needs a `name` and a `main` or `exports` entry, which can point to `.ts` files:

**../shared/package.json**

```json
{
  "name": "@acme/shared",
  "main": "./index.ts"
}
```

LangSmith Managed Agents copies the package into the build. `mda dev` reloads when you edit it, and `mda deploy` ships it.

## Next steps

> [card] [Quickstart](managed-agents-quickstart.md)
>
> Create and deploy your first Managed Agent with the `mda` CLI.

> [card] [Patterns](managed-agents-patterns.md)
>
> Combine memory, schedules, Slack channels, and async subagents into working agents.

> [card] [Design agent template](managed-agents-design-agent.md)
>
> A complete project that maps each root file to an LangSmith Managed Agents capability.

> [card] [Persistent Agent template](https://github.com/langchain-samples/Persistent-Agent)
>
> A complete project that maps each root file to a Managed Agents capability.

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-project-structure.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
