---
title: "materialize_extra_middleware"
description: "Return a fresh list of extra_middleware, invoking factory if supplied."
source: "https://reference.langchain.com/python/deepagents/profiles/harness/harness_profiles/HarnessProfile/materialize_extra_middleware"
category: "reference"
tags: [reference, deepagents, profiles, harness, harness_profiles, harnessprofile, materialize_extra_middleware]
---

# materialize_extra_middleware

> **Method** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/profiles/harness/harness_profiles/HarnessProfile/materialize_extra_middleware)

Return a fresh list of `extra_middleware`, invoking factory if supplied.

Each call returns a new list so consumers may mutate freely.

## Signature

```python
materialize_extra_middleware(
    self,
) -> list[AgentMiddleware]
```

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/1d7190f4b0456cc6205d535acfeb22d2a47e4d48/libs/deepagents/deepagents/profiles/harness/harness_profiles.py#L775)
