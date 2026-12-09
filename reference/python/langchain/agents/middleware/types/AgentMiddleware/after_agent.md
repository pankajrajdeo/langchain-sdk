---
title: "after_agent"
description: "Logic to run after the agent execution completes."
source: "https://reference.langchain.com/python/langchain/agents/middleware/types/AgentMiddleware/after_agent"
category: "reference"
tags: [reference, langchain, agents, middleware, types, agentmiddleware, after_agent]
---

# after_agent

> **Method** in `langchain`

📖 [View in docs](https://reference.langchain.com/python/langchain/agents/middleware/types/AgentMiddleware/after_agent)

Logic to run after the agent execution completes.

## Signature

```python
after_agent(
    self,
    state: StateT,
    runtime: Runtime[ContextT],
) -> dict[str, Any] | None
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `state` | `StateT` | Yes | The current agent state. |
| `runtime` | `Runtime[ContextT]` | Yes | The runtime context. |

## Returns

`dict[str, Any] | None`

Agent state updates to apply after agent execution.

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/8e4aab1e6fb2017a801324e97f1ec2fd50be29d2/libs/langchain_v1/langchain/agents/middleware/types.py#L652)
