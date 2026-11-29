---
title: "ModelRateLimitRetryMiddleware"
description: "Retry transient provider 429s around model calls."
source: "https://reference.langchain.com/python/deepagents/profiles/harness/_nvidia_nemotron_3_ultra/ModelRateLimitRetryMiddleware"
category: "reference"
tags: [reference, deepagents, profiles, harness, nvidia_nemotron_3_ultra, modelratelimitretrymiddleware]
---

# ModelRateLimitRetryMiddleware

> **Class** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/profiles/harness/_nvidia_nemotron_3_ultra/ModelRateLimitRetryMiddleware)

Retry transient provider 429s around model calls.

## Signature

```python
ModelRateLimitRetryMiddleware(
    self,
    retry_delays: tuple[float, ...] = _RATE_LIMIT_RETRY_DELAYS,
)
```

## Extends

- `AgentMiddleware`

## Constructors

```python
__init__(
    self,
    retry_delays: tuple[float, ...] = _RATE_LIMIT_RETRY_DELAYS,
) -> None
```

| Name | Type |
|------|------|
| `retry_delays` | `tuple[float, ...]` |

## Properties

- `name`

## Methods

- [`wrap_model_call()`](https://reference.langchain.com/python/deepagents/profiles/harness/_nvidia_nemotron_3_ultra/ModelRateLimitRetryMiddleware/wrap_model_call)
- [`awrap_model_call()`](https://reference.langchain.com/python/deepagents/profiles/harness/_nvidia_nemotron_3_ultra/ModelRateLimitRetryMiddleware/awrap_model_call)

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/f64ab00614b641e5d939222103456c29b16f6215/libs/deepagents/deepagents/profiles/harness/_nvidia_nemotron_3_ultra.py#L240)
