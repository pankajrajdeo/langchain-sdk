---
title: "APIResponseValidationError"
description: "- APIError"
source: "https://reference.langchain.com/python/langgraph-sdk/errors/APIResponseValidationError"
category: "reference"
tags: [reference, langgraph-sdk, errors, apiresponsevalidationerror]
---

# APIResponseValidationError

> **Class** in `langgraph_sdk`

📖 [View in docs](https://reference.langchain.com/python/langgraph-sdk/errors/APIResponseValidationError)

## Signature

```python
APIResponseValidationError(
    self,
    response: httpx.Response,
    body: object | None,
    *,
    message: str | None = None,
)
```

## Extends

- `APIError`

## Constructors

```python
__init__(
    self,
    response: httpx.Response,
    body: object | None,
    *,
    message: str | None = None,
) -> None
```

| Name | Type |
|------|------|
| `response` | `httpx.Response` |
| `body` | `object \| None` |
| `message` | `str \| None` |

## Properties

- `response`
- `status_code`

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/9dc953d76f84bc1428b9ede9f70f5afcc22602c4/libs/sdk-py/langgraph_sdk/errors.py#L58)
