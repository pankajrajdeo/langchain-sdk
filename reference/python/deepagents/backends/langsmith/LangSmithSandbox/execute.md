---
title: "execute"
description: "Execute a shell command inside the sandbox."
source: "https://reference.langchain.com/python/deepagents/backends/langsmith/LangSmithSandbox/execute"
category: "reference"
tags: [reference, deepagents, backends, langsmith, langsmithsandbox, execute]
---

# execute

> **Method** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/backends/langsmith/LangSmithSandbox/execute)

Execute a shell command inside the sandbox.

## Signature

```python
execute(
    self,
    command: str,
    *,
    timeout: int | None = None,
) -> ExecuteResponse
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `command` | `str` | Yes | Shell command string to execute. |
| `timeout` | `int \| None` | No | Maximum time in seconds to wait for the command to complete.  If `None`, uses the backend's default timeout.  A value of 0 disables the command timeout when the `langsmith[sandbox]` extra is installed. (default: `None`) |

## Returns

`ExecuteResponse`

`ExecuteResponse` containing output, exit code, and truncation flag.

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/1d7190f4b0456cc6205d535acfeb22d2a47e4d48/libs/deepagents/deepagents/backends/langsmith.py#L79)
