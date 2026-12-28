---
title: "excluded_as"
description: "Return the class that a class-form excluded_middleware entry must name to drop this middleware."
source: "https://reference.langchain.com/python/deepagents/middleware/_prompt_caching/_LazyPromptCachingMiddleware/excluded_as"
category: "reference"
tags: [reference, deepagents, middleware, prompt_caching, lazypromptcachingmiddleware, excluded_as]
---

# excluded_as

> **Attribute** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/middleware/_prompt_caching/_LazyPromptCachingMiddleware/excluded_as)

Return the class that a class-form `excluded_middleware` entry must name to drop this middleware.

A caller that names the real middleware class has imported it, so a
`sys.modules` lookup finds it without importing.

## Signature

```python
excluded_as: type[AgentMiddleware[Any, Any, Any]]
```

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/e01fa8682445afd1c7a383612f45fb20a25c6f33/libs/deepagents/deepagents/middleware/_prompt_caching.py#L59)
