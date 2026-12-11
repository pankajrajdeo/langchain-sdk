---
title: "Manage Context Hub for Managed Agents"
description: "Understand how LangSmith Managed Agents stores instructions, skills, and durable memory in LangSmith Context Hub."
source: "https://docs.langchain.com/langsmith/javascript/managed-agents-context-hub"
category: "docs"
tags: [docs, langsmith, javascript, managed-agents-context-hub]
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

# Manage Context Hub for Managed Agents

> Understand how LangSmith Managed Agents stores instructions, skills, and durable memory in LangSmith Context Hub.

LangSmith Managed Agents stores deploy-owned instructions and skills, and optional durable memory, in [LangSmith Context Hub](../use-the-context-hub.md). That split lets you change agent behavior without rebuilding application code, while the project remains the source of truth for lasting instruction and skill updates.

> [!NOTE]
>
> LangSmith Managed Agents is in [beta](../release-stages.md) on [LangSmith Cloud](../cloud.md), [Bring Your Own Cloud (BYOC)](../byoc.md), and [self-hosted LangSmith v0.18 or later](managed-agents-deploy.md#select-a-self-hosted-instance). Use Managed Agents CLI and SDK v0.10 or later for BYOC and v0.11 or later for self-hosted.

## What lives in Context Hub

| Content | Project source | Synced on `mda deploy` | Writable by the agent |
| - | - | - | - |
| System prompt | [`instructions.md`](managed-agents-instructions.md) | Yes | No |
| Skills | [`skills/`](managed-agents-skills.md) | Yes | No |
| Durable memory | Optional [`memory`](managed-agents-memory.md) declaration | Enables declared layers; does not overwrite existing memory | Yes, under the enabled `/memories/` mounts |

Tools, middleware, MCP connectors, channels, schedules, sandboxes, and the agent definition ship with the compiled deployment. They are not synced to Context Hub.

For ownership of managed runtime fields, see [Agent definition](managed-agents-agent-definition.md).

## Source of truth

The project and Context Hub both hold copies of `instructions.md` and `skills/`. Which copy wins depends on where you make lasting changes and how you resolve conflicts on deploy.

* **Project files**: Treat `instructions.md` and `skills/` in the project as the source of truth for lasting changes. Each `mda deploy` syncs those files into the agent's Context Hub repo.
* **Context Hub edits**: Edit files in Context Hub when you need a quick change that should apply without a code redeploy. Those Hub edits stay live until a later deploy overwrites them, or until you choose to keep the Hub copy when a conflict prompt appears.
* **Durable memory**: Enabled memory layers are writable by the agent. Agent memory is deployment-shared, assistant memory is shared by one assistant's callers, and user memory belongs to one authenticated person. Deploys do not overwrite existing memory.

## How deploy syncs context

`mda deploy` syncs deploy-owned context as part of the deploy pipeline:

* **Instructions and skills**: Each deploy updates the agent's Context Hub repo from the project files. Later deploys sync the project copies again. For skills, deploys also remove deployed skill files that no longer exist locally.
* **Durable memory**: The runtime mounts enabled layers at `/memories/agent/`, `/memories/assistant/`, or `/memories/user/`, subject to each layer's access rules. See [Memory](managed-agents-memory.md) for configuration and access defaults. Deploys do not overwrite content already stored there.
* **Conflicts**: If `instructions.md` or `skills/` changed in Context Hub since the last `mda deploy`, the CLI stops before syncing and asks whether to overwrite the Context Hub copy with the project copy. The default answer keeps the Context Hub version and skips syncing that section. In a non-interactive shell there is no prompt. The deploy exits with an error, and you must re-run with `--context-strategy overwrite` or `--context-strategy keep-hub`. Re-running `mda deploy` on its own reports the same conflict again.
* **Concurrent edits**: If the repo changes during the sync itself, the deploy fails with a commit conflict. Re-run `mda deploy`.

Interactive conflict prompt:

```text
◇  Checked Context Hub context
│
▲  Context Hub instructions.md changed since the last MDA sync.
│
◆  Overwrite Hub-edited instructions.md with the local version?
│  ○ Yes / ● No
└
```

Non-interactive conflict (CI or redirected output):

```text
└  Context Hub instructions.md and skills/ changed since the last MDA sync. Re-run with --context-strategy overwrite or --context-strategy keep-hub.
```

| Strategy | Effect |
| - | - |
| `overwrite` | Replace the Hub-edited `instructions.md` or `skills/` with the project copy, then continue the deploy. |
| `keep-hub` | Keep the Context Hub version, skip syncing that section, and continue the deploy. |

For the full deploy step list and flags, see the [CLI reference](managed-agents-cli.md#deploy-projects). For secrets routing and deploy options, see [Deploy an agent](managed-agents-deploy.md).

## Edit context in LangSmith

After a successful deploy:

1. Open the deployment in LangSmith.
2. Use the Details sidebar link to the Context Hub repo that holds the deployment's instructions, skills, and memories. Archived repos are labeled when the context is no longer live.
3. Edit files in Context Hub when you need a quick change that should apply without a code redeploy.

For lasting changes, edit the project copies and redeploy. For how deploy resolves Hub edits, see [Source of truth](#source-of-truth).

For browsing commits, promoting environments, and Context Hub concepts outside LangSmith Managed Agents, see [Use the Context Hub](../use-the-context-hub.md) and [Context engineering concepts](../context-engineering-concepts.md).

## Local development

`mda dev` creates a local Context Hub mock for instructions, skills, and memory. Local Studio sessions do not create or update the hosted Context Hub repo for a deployment.

For more information, see [Develop locally with LangSmith Studio](managed-agents-local-development.md).

## Choose where context belongs

| Goal | Use |
| - | - |
| Always-on system prompt | [Instructions](managed-agents-instructions.md) |
| Task-specific procedures | [Skills](managed-agents-skills.md) |
| Knowledge the agent learns and retains across threads | [Memory](managed-agents-memory.md) |
| Application logic and external calls | [Tools](managed-agents-tools.md), [MCP connectors](managed-agents-mcp-connectors.md), or [middleware](managed-agents-middleware.md) |

## See also

* [Project structure](managed-agents-project-structure.md)
* [Deploy an agent](managed-agents-deploy.md)
* [Use the Context Hub](../use-the-context-hub.md)
* [Manage contexts with the SDK](../manage-contexts-sdk.md)

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-context-hub.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
