---
title: "Work toward a goal over time"
description: "Store multi-turn goals in user memory and enforce follow-through with a shared per-user heartbeat."
source: "https://docs.langchain.com/langsmith/python/managed-agents-goal-oriented"
category: "docs"
tags: [docs, langsmith, managed-agents-goal-oriented]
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

# Work toward a goal over time

> Store multi-turn goals in user memory and enforce follow-through with a shared per-user heartbeat.

Some requests cannot finish in one turn: getting a contract signed, waiting for a pull request review, or coordinating meeting times. Like Claude Code `/goal` or Muse Goals, a goal-oriented agent tracks an outcome over time and messages the person only when something changes or needs input.

You do not hardcode goals in the agent definition. Instead, the agent creates and updates a markdown file in [user memory](managed-agents-memory.md) whenever a person asks for an outcome that needs follow-through, and a recurring [heartbeat](managed-agents-heartbeats.md) enforces progress. Sharing one per-user heartbeat across all active goals avoids hitting [schedule limits](managed-agents-schedules.md#schedule-limits) and keeps goal state in one directory.

> [!NOTE]
>
> LangSmith Managed Agents is in [beta](../release-stages.md) on [LangSmith Cloud](../cloud.md), [Bring Your Own Cloud (BYOC)](../byoc.md), and [self-hosted LangSmith v0.18 or later](managed-agents-deploy.md#select-a-self-hosted-instance). Use Managed Agents CLI and SDK v0.10 or later for BYOC and v0.11 or later for self-hosted.

## How it works

| Piece | Where it lives | Purpose |
| - | - | - |
| **Goal files** | `/memories/user/goals/<slug>.md` | Created and updated dynamically by the agent at runtime; store each goal's status, desired outcome, current state, next step, and optional `next_check`. |
| **Goals skill** | `skills/goals/SKILL.md` | Defines the goal schema, heartbeat check procedure, quiet-by-default replies, and approval rules. |
| **Enforcement loop** | [Heartbeats](managed-agents-heartbeats.md) | One shared hourly heartbeat per person wakes the agent to inspect active goal files and advance them. |

## Add the goals skill and instructions

Put the goal file schema and check loop in a [skill](managed-agents-skills.md) so the rules load only when working on goals or during a heartbeat:

**skills/goals/SKILL.md**

```markdown
---
name: goals
description: "Track multi-turn outcomes in /memories/user/goals/ and advance them during hourly heartbeats."
---

# Goals

A goal has a concrete finish line, such as getting a meeting booked, getting a
review approved, or waiting for a release. For recurring work without an end
state (such as a weekly summary), use a dedicated schedule or playbook instead.

## Records

When a person asks for an outcome that needs follow-through, create one file per
goal at `/memories/user/goals/<slug>.md` with frontmatter fields `status`
(`active`, `paused`, `completed`, `abandoned`), `created`, `updated`, and
optional `next_check` (ISO 8601 timestamp with UTC offset). Include sections for
`Desired outcome`, `Context`, `Current state`, `Next step`, and
`Last heartbeat`. Keep a short pointer to this directory in
`/memories/user/AGENTS.md` rather than duplicating the list.

## Each heartbeat

1. List `/memories/user/goals/`. If empty or missing, reply `[quiet]`.
2. Read `active` goals whose `next_check` is absent or in the past. Skip
   `paused`, `completed`, and `abandoned` goals.
3. Verify current state with your tools. Do not assume progress.
4. Advance work only within existing authorization. Ask before sending
   messages, booking, or taking irreversible actions, even if the goal file
   mentions them.
5. Update `Current state`, `Next step`, `Last heartbeat`, and `updated`. Mark
   verified outcomes `completed` and revise `next_check` when waiting.
6. Send a short DM for meaningful progress, completion, or a blocker. Do not
   repeat a question already waiting on the person. Otherwise reply `[quiet]`.
```

Keep `instructions.md` brief and direct:

**instructions.md**

```markdown
# Goal agent

Finish every request in the current turn when possible. For an outcome that
needs follow-through, follow the `goals` skill and record it in
`/memories/user/goals/<slug>.md`. In a shared channel, personal memory is
unavailable: ask the person to continue in a DM to track a goal.

A recurring heartbeat checks active goals automatically. Never create a polling
schedule per goal. Pause or complete a goal in its file instead of cancelling
the heartbeat. On a heartbeat with nothing to report, reply exactly `[quiet]`.
```

## Enforce goals with a heartbeat

Use the [Heartbeats](managed-agents-heartbeats.md) pattern (`channels/slack`, `memory`, and `middleware/heartbeat`) to wake the agent on a recurring schedule for each person. Pass a goals-focused prompt into the heartbeat middleware and wire the agent factory with your tools:

> [!NOTE]
>
> This example requires `managed-deepagents` version 0.11 or later and the matching `mda` CLI.

**agent.py**

```python
from managed_deepagents import (
    ManagedServerRuntime,
    MemoryLayer,
    SlackChannelAddress,
    define_deep_agent,
    define_memory,
)

from middleware.heartbeat import HeartbeatMiddleware

GOALS_HEARTBEAT_PROMPT = (
    "Hourly heartbeat: follow the goals skill. Check active goals in "
    "/memories/user/goals/, advance work within existing approvals, and update "
    "each file. Report meaningful progress, completion, or a blocker. "
    "Otherwise reply exactly [quiet]."
)

def is_slack_dm(runtime: ManagedServerRuntime) -> bool:
    origin = runtime.thread.origin if runtime.thread else None
    address = origin.channel.address if origin else None
    return isinstance(address, SlackChannelAddress) and address.conversation_id.startswith("D")

def agent(runtime: ManagedServerRuntime):
    extra = (
        {"memory": define_memory(user=MemoryLayer())}
        if is_slack_dm(runtime)
        else {}
    )
    return define_deep_agent(
        name="goal-agent",
        model="openai:gpt-6.1-sol",
        tools=[{"type": "web_search"}],
        middleware=[HeartbeatMiddleware(prompt=GOALS_HEARTBEAT_PROMPT)],
        **extra,
    )
```

See [Heartbeats](managed-agents-heartbeats.md) for the full `middleware/heartbeat`, `channels/slack`, and `memory` setup, along with usage considerations for hourly ticks.

## Try it

[Deploy the agent](managed-agents-deploy.md) and send it a direct message in Slack, such as "Tell me when LangChain publishes its next release." The agent checks immediately, saves a goal file under `/memories/user/goals/` if the release is not out yet, and provisions your hourly heartbeat. On quiet hours, the heartbeat updates `Last heartbeat` and posts nothing. Once the release ships, it marks the goal `completed` and sends a direct message.

## Extend the pattern

* Connect [MCP servers](managed-agents-mcp-connectors.md) such as GitHub, Linear, or a calendar so heartbeats inspect live state and draft next steps.
* Tune the [heartbeat](managed-agents-heartbeats.md) cadence or defer heartbeat creation until the first goal file is written to limit idle runs.
* Pair goals with [Playbooks](managed-agents-playbooks.md) for recurring workflows that have no finish line.

## See also

* [Heartbeats](managed-agents-heartbeats.md): provision the idempotent per-user enforcement loop.
* [Memory](managed-agents-memory.md): configure user memory and per-run access.
* [Skills](managed-agents-skills.md): package repeatable procedures outside `instructions.md`.
* [Watch mode](managed-agents-watch-mode.md): schedule one-time check-ins in shared Slack threads.

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-goal-oriented.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
