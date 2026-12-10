---
title: "ConflictError"
description: "- APIStatusError"
source: "https://reference.langchain.com/python/langgraph-sdk/errors/ConflictError"
category: "reference"
tags: [reference, langgraph-sdk, errors, conflicterror]
---

# ConflictError

> **Class** in `langgraph_sdk`

📖 [View in docs](https://reference.langchain.com/python/langgraph-sdk/errors/ConflictError)

## Signature

```python
ConflictError(
    self,
    message: str,
    *,
    response: httpx.Response,
    body: object | None,
)
```

## Extends

- `APIStatusError`

## Properties

- `status_code`

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/9dc953d76f84bc1428b9ede9f70f5afcc22602c4/libs/sdk-py/langgraph_sdk/errors.py#L120)
