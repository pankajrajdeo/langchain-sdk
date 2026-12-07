---
title: "abefore_agent"
description: "Load memory content before agent execution."
source: "https://reference.langchain.com/python/deepagents/middleware/memory/MemoryMiddleware/abefore_agent"
category: "reference"
tags: [reference, deepagents, middleware, memory, memorymiddleware, abefore_agent]
---

# abefore_agent

> **Method** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/middleware/memory/MemoryMiddleware/abefore_agent)

Load memory content before agent execution.

Loads memory from all configured sources and stores in state.
Only loads if not already present in state.

## Signature

```python
abefore_agent(
    self,
    state: MemoryState,
    runtime: Runtime,
    config: RunnableConfig,
) -> MemoryStateUpdate | None
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `state` | `MemoryState` | Yes | Current agent state. |
| `runtime` | `Runtime` | Yes | Runtime context. |
| `config` | `RunnableConfig` | Yes | Runnable config. |

## Returns

`MemoryStateUpdate | None`

State update with memory_contents populated.

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/1d7190f4b0456cc6205d535acfeb22d2a47e4d48/libs/deepagents/deepagents/middleware/memory.py#L331)
