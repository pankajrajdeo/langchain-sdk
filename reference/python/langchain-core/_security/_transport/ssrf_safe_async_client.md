---
title: "ssrf_safe_async_client"
description: "Create an httpx.AsyncClient with SSRF protection."
source: "https://reference.langchain.com/python/langchain-core/_security/_transport/ssrf_safe_async_client"
category: "reference"
tags: [reference, langchain-core, security, transport, ssrf_safe_async_client]
---

# ssrf_safe_async_client

> **Function** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/_security/_transport/ssrf_safe_async_client)

Create an `httpx.AsyncClient` with SSRF protection.

Drop-in replacement for `httpx.AsyncClient(...)` - callers just swap
the constructor call.  Transport-specific kwargs (`verify`, `cert`,
`retries`, etc.) are forwarded to the inner `AsyncHTTPTransport`;
everything else goes to the `AsyncClient`.

## Signature

```python
ssrf_safe_async_client(
    policy: SSRFPolicy = DEFAULT_SSRF_POLICY,
    kwargs: object = {},
) -> httpx.AsyncClient
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/4ff349f6f030ec4b6aefb0813f65077980d0b283/libs/core/langchain_core/_security/_transport.py#L226)
