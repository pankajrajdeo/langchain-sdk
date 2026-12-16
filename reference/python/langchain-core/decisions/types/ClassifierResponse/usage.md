---
title: "usage"
description: "Token usage reported for the request, or None when not reported."
source: "https://reference.langchain.com/python/langchain-core/decisions/types/ClassifierResponse/usage"
category: "reference"
tags: [reference, langchain-core, decisions, types, classifierresponse, usage]
---

# usage

> **Attribute** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/decisions/types/ClassifierResponse/usage)

Token usage reported for the request, or `None` when not reported.

Providers may supply only `input_tokens` and `output_tokens`. A missing count is
treated as `0`, and `total_tokens` defaults to their sum.

## Signature

```python
usage: UsageMetadata | None = None
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/7f785342578c8a3b0353fdf2fa25438c57c8f84c/libs/core/langchain_core/decisions/types.py#L349)
