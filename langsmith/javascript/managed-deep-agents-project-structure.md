---
title: "Managed Deep Agents project structure"
description: "Understand the project layout for Managed Deep Agents."
source: "https://docs.langchain.com/langsmith/javascript/managed-deep-agents-project-structure"
category: "docs"
tags: [docs, langsmith, javascript, managed-deep-agents-project-structure]
---

# Managed Deep Agents project structure

> Understand the project layout for Managed Deep Agents.

A Managed Deep Agents project is a normal TypeScript package with one required root agent entry. Other paths are either ordinary modules you import, or files and directories that MDA discovers to enable managed capabilities.

> [!NOTE]
>
> Managed Deep Agents is in **public [beta](../release-stages.md)** on [LangSmith Cloud](../cloud.md) and [Bring Your Own Cloud (BYOC)](../byoc.md). Use Managed Deep Agents CLI and SDK v0.10 or later for BYOC.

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

The only required file is `agent.ts` or `agent.tsx` at the project root containing the [agent definition](managed-deep-agents-agent-definition.md) as a named `agent`. It must export a named `agent` created with `defineDeepAgent`. Use only one agent entry in a project.

The layout above shows the common `.ts` names. TypeScript managed declarations also accept the supported `.tsx`, `.mts`, or `.cts` variants.

## How MDA treats project files

* **Managed context**: [`instructions.md`](managed-deep-agents-instructions.md) defines the system prompt. Each directory under [`skills/`](managed-deep-agents-skills.md) contains task-specific instructions, such as a `SKILL.md` and any supporting files. MDA syncs both `instructions.md` and `skills/` to [Context Hub](managed-deep-agents-context-hub.md). Optional [durable memory](managed-deep-agents-memory.md) is also backed by Context Hub.

* **Application code**: Files under [`tools/`](managed-deep-agents-tools.md) and [`middleware/`](managed-deep-agents-middleware.md) are ordinary project modules. Import them from the agent entry.

* **Managed configuration**: Certain paths enable capabilities when present. For `channels/` and `schedules/`, only direct children are managed declarations; nested modules are not.

  | Path | Enables |
  | - | - |
  | `identity.ts` | [Caller authentication](managed-deep-agents-identity.md) |
  | `memory.ts` | [Durable memory](managed-deep-agents-memory.md) |
  | `channels/<name>.ts` | [Messaging channels](managed-deep-agents-channels.md) |
  | `tools/mcp.ts` | [MCP connectors](managed-deep-agents-mcp-connectors.md) |
  | `schedules/<name>.ts` | [Cron schedules](managed-deep-agents-schedules.md) |
  | `sandbox/index.ts` | [Sandbox filesystem and shell](managed-deep-agents-sandboxes.md) |

  `tools/` holds ordinary modules with one exception. `tools/mcp.ts` is a managed declaration and exports a named `mcp`. Every other module under `tools/` is application code you import.

* **Dependencies and secrets**: Declare dependencies in `package.json`. MDA loads `.env` locally and forwards non-reserved values as deployment secrets. Reserved platform variables and `.env` files are not included in the build archive. For more information, see [Deploy a Managed Deep Agent](managed-deep-agents-deploy.md).

* **Evals**: Managed Deep Agents [evals](managed-deep-agents-evals.md) are Harbor evals. Run `mda evals init -i` and develop tasks with a coding agent and the `eval-engineering` skill. Generated runtime files stay under `.mda/evals/` and are not included in the deployed agent build.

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

MDA copies the package into the build. `mda dev` reloads when you edit it, and `mda deploy` ships it.

## Next steps

> [card] [Quickstart](managed-deep-agents-quickstart.md)
>
> Create and deploy your first Managed Deep Agent with the `mda` CLI.

> [card] [Daily digest](managed-deep-agents-tutorial.md)
>
> Add durable memory and a daily schedule to the quickstart research assistant.

> [card] [Design agent template](managed-deep-agents-design-agent.md)
>
> A complete project that maps each root file to an MDA capability.

> [card] [Paid media agent template](managed-deep-agents-paid-media-agent.md)
>
> A complete project that maps each root file to an MDA capability.

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-deep-agents-project-structure.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
