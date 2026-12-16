---
title: "before_agent"
description: "Classify the latest task and store the complete routing answer."
source: "https://reference.langchain.com/python/langchain/agents/middleware/model_router/ModelRouterMiddleware/before_agent"
category: "reference"
tags: [reference, langchain, agents, middleware, model_router, modelroutermiddleware, before_agent]
---

# before_agent

> **Method** in `langchain`

📖 [View in docs](https://reference.langchain.com/python/langchain/agents/middleware/model_router/ModelRouterMiddleware/before_agent)

Classify the latest task and store the complete routing answer.

## Signature

```python
before_agent(
    self,
    state: _ModelRouterState,
    runtime: Runtime[ContextT],
) -> dict[str, ChoiceAnswer]
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/10e49245bf80fac129416d3857e21cc03abd7db8/libs/langchain_v1/langchain/agents/middleware/model_router.py#L151)
