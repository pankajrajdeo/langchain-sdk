---
title: "Run a per-user heartbeat"
description: "Wake up on a regular cadence for each person to check on pending work and stay silent unless action is needed."
source: "https://docs.langchain.com/langsmith/javascript/managed-agents-heartbeats"
category: "docs"
tags: [docs, langsmith, javascript, managed-agents-heartbeats]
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

# Run a per-user heartbeat

> Wake up on a regular cadence for each person to check on pending work and stay silent unless action is needed.

Always-on assistants often need to wake up on a regular cadence for each person to review open work, check connected tools, or surface blockers. Instead of creating a separate schedule for every task, give each person one shared recurring check-in.

A heartbeat runs in the background on a fixed interval as that person (with their own memory and tool connections) and stays silent unless there is something worth messaging them about. Each person gets their own heartbeat automatically the first time they message the agent.

> [!NOTE]
>
> LangSmith Managed Agents is in [beta](../release-stages.md) on [LangSmith Cloud](../cloud.md), [Bring Your Own Cloud (BYOC)](../byoc.md), and [self-hosted LangSmith v0.18 or later](managed-agents-deploy.md#select-a-self-hosted-instance). Use Managed Agents CLI and SDK v0.10 or later for BYOC and v0.11 or later for self-hosted.

## How it works

| Piece | Where it lives | Purpose |
| - | - | - |
| **Heartbeat middleware** | `middleware/heartbeat.{py,ts}` | Automatically ensures each person has one recurring schedule on their first Slack DM. |
| **DM-scoped factory** | `agent.{py,ts}` | Mounts [user memory](managed-agents-memory.md) on live Slack DMs and scheduled DM runs via `SlackChannelAddress`. |
| **Quiet-by-default prompt** | `instructions.md` or a [skill](managed-agents-skills.md) | Defines what each tick inspects and keeps silent runs from posting to Slack. |

## Provision one heartbeat per user

Add [middleware](managed-agents-middleware.md) that ensures one hourly user-owned heartbeat on each person's Slack direct message. Passing `key` with `"do_nothing"` makes schedule creation idempotent:

> [!NOTE]
>
> This example requires `managed-deepagents` version 0.11 or later and the matching `mda` CLI.

Install the middleware and model packages:

```bash
npm install langchain @langchain/openai
```

**middleware/heartbeat.ts**

```ts
import { createMiddleware } from "langchain";
import type { ManagedRuntime } from "managed-deepagents";

const DEFAULT_HEARTBEAT_PROMPT =
  "Hourly heartbeat: inspect pending work in /memories/user/ and check connected tools for changes. Report meaningful progress, completion, or a blocker. Otherwise reply exactly [quiet].";

export function createHeartbeatMiddleware(
  prompt = DEFAULT_HEARTBEAT_PROMPT,
  cron = "0 * * * *",
) {
  return createMiddleware({
    name: "HeartbeatMiddleware",
    beforeAgent: async (_state, runtime) => {
      const managed = runtime as ManagedRuntime;
      const principal = managed.serverInfo?.principal;
      const channel = managed.thread?.origin?.channel;
      const address = channel?.address;
      if (
        principal?.kind !== "person" ||
        address?.provider !== "slack" ||
        !address.conversationId.startsWith("D") ||
        channel?.event?.type !== "message"
      ) {
        return;
      }
      await managed.schedules!.create({
        owner: { type: "user" },
        cron,
        timezone: "UTC",
        newThread: true,
        prompt,
        key: "heartbeat",
        ifExists: "do_nothing",
      });
    },
  });
}
```

Checking `channel?.event?.type === "message"` skips scheduled runs and interrupt resumes. Checking that `conversationId` starts with `"D"` skips shared channels and group direct messages.

Each tick is a model run, so an hourly heartbeat adds 24 runs a day per person who sends a direct message, even when quiet. Lower the cron frequency or defer creation until the person opts in to reduce usage.

## Configure Slack, user memory, and the agent factory

Enable a [Slack channel](managed-agents-channels-slack.md#add-a-slack-channel) with working status off (so `[quiet]` ticks stay invisible) and declare user memory at the project root:

**channels/slack.ts**

```ts
import { channels } from "managed-deepagents";

export const channel = channels.slack({
  name: "Heartbeat Agent",
  status: false,
});
```

**memory.ts**

```ts
import { defineMemory, memoryLayer } from "managed-deepagents";

export const memory = defineMemory({ user: memoryLayer() });
```

Scheduled runs do not carry a live Slack event, so default memory access denies user memory on them. Use an [agent factory](managed-agents-agent-definition.md#select-configuration-per-run) to mount user memory whenever the thread's [channel address](managed-agents-runtime.md#channel) is a Slack direct message, including scheduled runs:

**agent.ts**

```ts
import {
  defineDeepAgent,
  defineMemory,
  memoryLayer,
  type ManagedServerRuntime,
} from "managed-deepagents";

import { createHeartbeatMiddleware } from "./middleware/heartbeat";

function isSlackDm(runtime: ManagedServerRuntime): boolean {
  const address = runtime.thread?.origin?.channel.address;
  return (
    address?.provider === "slack" && address.conversationId.startsWith("D")
  );
}

export function agent(runtime: ManagedServerRuntime) {
  return defineDeepAgent({
    name: "heartbeat-agent",
    model: "openai:gpt-6.1-sol",
    middleware: [createHeartbeatMiddleware()],
    memory: isSlackDm(runtime)
      ? defineMemory({ user: memoryLayer() })
      : undefined,
  });
}
```

Omitting `memory` outside Slack direct messages preserves default access rules: shared channels stay denied and verified Studio sessions still mount user memory for local testing.

Add quiet-by-default guidance in `instructions.md`:

**instructions.md**

```markdown
# Heartbeat agent

Middleware manages one recurring personal heartbeat. On each heartbeat tick,
post a short DM only when there is meaningful progress, a completion, or a
blocker needing the person. Otherwise reply exactly `[quiet]`.
```

An exact `[quiet]` reply posts nothing to Slack.

## Try it

[Deploy the agent](managed-agents-deploy.md) and send it a direct message in Slack. Confirm the middleware creates one `heartbeat` schedule owned by you, and verify quiet ticks post nothing to Slack.

## Extend the pattern

* Pair this heartbeat with [Goals](managed-agents-goal-oriented.md) so each tick inspects `/memories/user/goals/` and advances multi-turn work automatically.
* Add a rate-limited proactivity file (`/memories/user/proactivity.md`) to let the heartbeat make rare unsolicited offers with a 24-hour ceiling and a 7-day backoff after silence.
* Provision both `heartbeat` and [Dreaming](managed-agents-dreaming.md) from one shared per-user schedules middleware.

## See also

* [Goals](managed-agents-goal-oriented.md): enforce multi-turn goal files using a heartbeat.
* [Dreaming](managed-agents-dreaming.md): pair per-user schedules with overnight memory consolidation.
* [Schedules](managed-agents-schedules.md): configure keyed idempotent runtime schedules.
* [Middleware](managed-agents-middleware.md): add custom lifecycle hooks to an agent.

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-heartbeats.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
