---
title: "HttpClient"
description: "Handle async requests to the LangGraph API."
source: "https://reference.langchain.com/python/langgraph-sdk/_async/http/HttpClient"
category: "reference"
tags: [reference, langgraph-sdk, async, http, httpclient]
---

# HttpClient

> **Class** in `langgraph_sdk`

📖 [View in docs](https://reference.langchain.com/python/langgraph-sdk/_async/http/HttpClient)

Handle async requests to the LangGraph API.

Adds additional error messaging & content handling above the
provided httpx client.

## Signature

```python
HttpClient(
    self,
    client: httpx.AsyncClient,
)
```

## Constructors

```python
__init__(
    self,
    client: httpx.AsyncClient,
) -> None
```

| Name | Type |
|------|------|
| `client` | `httpx.AsyncClient` |

## Properties

- `client`

## Methods

- [`get()`](https://reference.langchain.com/python/langgraph-sdk/_async/http/HttpClient/get)
- [`post()`](https://reference.langchain.com/python/langgraph-sdk/_async/http/HttpClient/post)
- [`put()`](https://reference.langchain.com/python/langgraph-sdk/_async/http/HttpClient/put)
- [`patch()`](https://reference.langchain.com/python/langgraph-sdk/_async/http/HttpClient/patch)
- [`delete()`](https://reference.langchain.com/python/langgraph-sdk/_async/http/HttpClient/delete)
- [`request_reconnect()`](https://reference.langchain.com/python/langgraph-sdk/_async/http/HttpClient/request_reconnect)
- [`stream()`](https://reference.langchain.com/python/langgraph-sdk/_async/http/HttpClient/stream)

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/288f4046d72b2af31b1c5a9b3b8f5ce6a97ed0db/libs/sdk-py/langgraph_sdk/_async/http.py#L29)
