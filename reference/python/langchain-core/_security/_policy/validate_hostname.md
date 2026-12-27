---
title: "validate_hostname"
description: "Validate a hostname against the SSRF policy."
source: "https://reference.langchain.com/python/langchain-core/_security/_policy/validate_hostname"
category: "reference"
tags: [reference, langchain-core, security, policy, validate_hostname]
---

# validate_hostname

> **Function** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/_security/_policy/validate_hostname)

Validate a hostname against the SSRF policy.

Raises SSRFBlockedError if the hostname is blocked.

## Signature

```python
validate_hostname(
    hostname: str,
    policy: SSRFPolicy,
) -> None
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/81934f246e3dc226f68f247e7c1b400cf7495d10/libs/core/langchain_core/_security/_policy.py#L220)
