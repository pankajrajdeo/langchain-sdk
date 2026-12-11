---
title: "ModelFallbackMiddleware"
description: "Automatic fallback to alternative models on errors."
source: "https://reference.langchain.com/python/langchain/agents/middleware/model_fallback/ModelFallbackMiddleware"
category: "reference"
tags: [reference, langchain, agents, middleware, model_fallback, modelfallbackmiddleware]
---

# ModelFallbackMiddleware

> **Class** in `langchain`

📖 [View in docs](https://reference.langchain.com/python/langchain/agents/middleware/model_fallback/ModelFallbackMiddleware)

Automatic fallback to alternative models on errors.

Retries failed model calls with alternative models in sequence until
success or all models exhausted. Primary model specified in `create_agent`.

## Signature

```python
ModelFallbackMiddleware(
    self,
    first_model: str | BaseChatModel,
    additional_models: str | BaseChatModel = (),
    *,
    fallback_on: FallbackOn = (Exception,),
)
```

## Description

**Example:**

```python
from langchain.agents.middleware import ModelFallbackMiddleware
from langchain.agents import create_agent

fallback = ModelFallbackMiddleware(
    "openai:gpt-5.5",  # Try first on error
    "anthropic:claude-sonnet-5-5",  # Then this
)

agent = create_agent(
    model="openai:gpt-5.5",  # Primary model
    middleware=[fallback],
)

# If primary fails: tries gpt-5.5, then claude-sonnet-5-5
result = await agent.invoke({"messages": [HumanMessage("Hello")]})
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `first_model` | `str \| BaseChatModel` | Yes | First fallback model (string name or instance). |
| `*additional_models` | `str \| BaseChatModel` | No | Additional fallbacks in order. (default: `()`) |
| `fallback_on` | `FallbackOn` | No | Exception types that trigger fallback, or a synchronous predicate that receives the exception and returns `True` to try the next model. Applies to both sync and async calls. Non-matching errors propagate unchanged from any model. LangGraph control-flow exceptions always propagate without consulting the filter. (default: `(Exception,)`) |

## Extends

- `AgentMiddleware[AgentState[ResponseT], ContextT, ResponseT]`

## Constructors

```python
__init__(
    self,
    first_model: str | BaseChatModel,
    additional_models: str | BaseChatModel = (),
    *,
    fallback_on: FallbackOn = (Exception,),
) -> None
```

| Name | Type |
|------|------|
| `first_model` | `str \| BaseChatModel` |
| `additional_models` | `str \| BaseChatModel` |
| `fallback_on` | `FallbackOn` |

## Properties

- `fallback_on`
- `models`

## Methods

- [`wrap_model_call()`](https://reference.langchain.com/python/langchain/agents/middleware/model_fallback/ModelFallbackMiddleware/wrap_model_call)
- [`awrap_model_call()`](https://reference.langchain.com/python/langchain/agents/middleware/model_fallback/ModelFallbackMiddleware/awrap_model_call)

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/46707462845632924d7f262f80ca8eac9cd3a557/libs/langchain_v1/langchain/agents/middleware/model_fallback.py#L352)
