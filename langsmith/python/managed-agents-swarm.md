---
title: "Coordinate work with a swarm"
description: "Fan out parallel work with the built-in general-purpose async subagent, specialized workers, and conversation forks."
source: "https://docs.langchain.com/langsmith/python/managed-agents-swarm"
category: "docs"
tags: [docs, langsmith, managed-agents-swarm]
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

# Coordinate work with a swarm

> Fan out parallel work with the built-in general-purpose async subagent, specialized workers, and conversation forks.

Running a multi-part investigation, research request, or complex task in one thread is slow and fills a single context window with raw details and dead ends. A swarm delegates independent workstreams to parallel [async subagents](managed-agents-subagents.md#async-subagents) so each worker runs in its own context window while the lead agent keeps talking to the user.

Every deployed agent includes a built-in `general-purpose` async subagent that inherits the lead's model, tools, and skills. You can fan out dynamic parallel work with zero subagent setup, then add custom async subagents when you want a dedicated role, a fresh-eyes reviewer, or a forked copy of the conversation.

> [!NOTE]
>
> LangSmith Managed Agents is in [beta](../release-stages.md) on [LangSmith Cloud](../cloud.md), [Bring Your Own Cloud (BYOC)](../byoc.md), and [self-hosted LangSmith v0.18 or later](managed-agents-deploy.md#select-a-self-hosted-instance). Use Managed Agents CLI and SDK v0.10 or later for BYOC and v0.11 or later for self-hosted.

## Start with the built-in general-purpose subagent

Every agent served by `mda dev` or a deployment includes an async [`general-purpose`](../../deepagents/subagents.md#the-general-purpose-subagent) subagent automatically. You do not need to declare `subagents` to run a parallel swarm:

> [!NOTE]
>
> This Python example requires `managed-deepagents>=0.10.4` and the matching `mda` CLI.

**agent.py**

```python
from managed_deepagents import define_deep_agent

agent = define_deep_agent(
    name="swarm-agent",
    model="openai:gpt-6.1-sol",
)
```

`general-purpose` inherits the lead's model, tools, MCP servers, and skills. It fits any self-contained task whose count or shape depends on the request: one worker per affected service, per hypothesis, per repository, or per open question.

Instruct the lead in `instructions.md` to delegate proactively to `general-purpose` whenever a request breaks into independent workstreams:

**instructions.md**

```markdown
# Parallel delegation

Whenever a request splits into independent workstreams (such as multiple
questions, repositories, services, or research angles), launch parallel
`general-purpose` tasks in the same turn with `start_async_task` so you can
keep talking while they run. Use `task` instead when you need every result
before replying.

Each `general-purpose` task starts in a clean context window and does not see
this conversation. Include the scope, relevant facts, constraints, and expected
output in every description. When tasks report back, synthesize their findings
into one clear answer.
```

Each task runs in its own thread, shares the lead's sandbox, and notifies the lead automatically when it finishes.

## Add specialized and forked async subagents

Add custom async subagents alongside `general-purpose` when you want reusable prompts, fresh-eyes checks, or full conversation history. One common split is a lead planner, parallel workers, and an independent judge (see Cursor's [Scaling long-running autonomous coding](https://cursor.com/blog/scaling-agents)):

| Role | Subagent | Mode | Responsibility |
| - | - | - | - |
| **Planner (lead)** | Lead agent | Main thread | Owns scope, decomposes work into non-overlapping tasks, and synthesizes results |
| **Workers** | Built-in `general-purpose` or `worker` | Isolated | Execute bounded tasks in parallel without coordinating with other workers |
| **Judge** | `judge` | Isolated | Evaluates completed outputs with fresh eyes and decides whether another cycle is needed |
| **Fork** | `clone` | `mode: "fork"` | Runs background work that depends on the full conversation history so far |

**agent.py**

```python
from managed_deepagents import define_deep_agent

agent = define_deep_agent(
    name="swarm-agent",
    model="openai:gpt-6.1-sol",
    subagents=[
        {
            "name": "worker",
            "description": "Executes one bounded, self-contained task in depth.",
            "system_prompt": "Complete the assigned task thoroughly. Verify claims against primary sources and cite evidence.",
            "async": True,
        },
        {
            "name": "judge",
            "description": "Evaluates a draft, root-cause report, or completed cycle with fresh eyes.",
            "system_prompt": "Check whether the work meets its goal. List gaps, unsupported claims, or whether another cycle is needed.",
            "async": True,
        },
        {
            "name": "clone",
            "description": "A copy of the lead that starts with this conversation.",
            "system_prompt": "Continue the requested work using the conversation context.",
            "async": True,
            "mode": "fork",
        },
    ],
)
```

Update `instructions.md` so the lead plans non-overlapping tasks and runs a fresh-eyes judge cycle before finishing:

**instructions.md**

```markdown
# Planner and workers

Break large or multi-part requests into non-overlapping tasks and launch
parallel `worker` or `general-purpose` tasks in the same turn with
`start_async_task`. Include all required context, scope, and expected output
in each description.

Use `clone` when background work depends heavily on what has already been said
in this conversation. After workers finish, pass the combined output to `judge`
with fresh eyes to verify completion or identify what needs another cycle.
```

## Try it

Run the agent with `mda dev` or [deploy it](managed-agents-deploy.md). Give it a multi-part request, such as investigating an incident across services or comparing several repositories. Confirm the lead fans out parallel async tasks in one turn, keeps responding while they run, and synthesizes their findings once they report back.

## Extend the pattern

* Add read-only [tools](managed-agents-tools.md) or [MCP servers](managed-agents-mcp-connectors.md) so workers pull live logs, commits, and issues; scope `mcp` per subagent to restrict credentials.
* Add a [Slack channel](managed-agents-channels-slack.md) so teammates can start an investigation in a thread and keep chatting while background tasks run.
* Assign a faster or cheaper `model` to high-volume `worker` tasks while keeping a stronger model on the lead and `judge`.

## See also

* [Subagents](managed-agents-subagents.md): configure delegation, `mode: "fork"`, and per-subagent MCP servers.
* [Async subagents](../../deepagents/async-subagents.md): manage background task lifecycles.

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-swarm.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
