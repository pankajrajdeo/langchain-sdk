---
title: "configure_trace_policy"
description: "Set the process-wide default TracePolicy for agent spans."
source: "https://reference.langchain.com/python/langchain/agents/middleware/_trace_policy/configure_trace_policy"
category: "reference"
tags: [reference, langchain, agents, middleware, trace_policy, configure_trace_policy]
---

# configure_trace_policy

> **Function** in `langchain`

📖 [View in docs](https://reference.langchain.com/python/langchain/agents/middleware/_trace_policy/configure_trace_policy)

Set the process-wide default `TracePolicy` for agent spans.

Applies to middleware hook spans and to the agent's `model` node span, which
would otherwise record the full agent state on every model call. The chat model
call inside that node keeps its own span and payload.

Call once at startup. A middleware's own `trace_policy` overrides this wholesale
for that middleware's hook spans (no field-level merge). Pass `None` to clear the
default.

## Signature

```python
configure_trace_policy(
    policy: TracePolicy | None,
) -> None
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/1203fe148d1cfbb3d2d1b98a3b3ea273ca22e17e/libs/langchain_v1/langchain/agents/middleware/_trace_policy.py#L23)
