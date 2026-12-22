---
title: "perform_string_replacement"
description: "Perform string replacement with occurrence validation."
source: "https://reference.langchain.com/python/deepagents/backends/context_hub/perform_string_replacement"
category: "reference"
tags: [reference, deepagents, backends, context_hub, perform_string_replacement]
---

# perform_string_replacement

> **Function** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/backends/utils/perform_string_replacement)

Perform string replacement with occurrence validation.

`old_string` is matched exactly first. If it is absent and either side has
CR line breaks, matching retries against the LF-normalized text that read
tools return. In a file whose every line break is CRLF, line breaks the
edit inserts are written as CRLF; a normalized match in any other file
returns LF line breaks.

## Signature

```python
perform_string_replacement(
    content: str,
    old_string: str,
    new_string: str,
    replace_all: bool = False,
) -> tuple[str, int] | str
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `content` | `str` | Yes | Original content |
| `old_string` | `str` | Yes | String to replace |
| `new_string` | `str` | Yes | Replacement string |
| `replace_all` | `bool` | No | Whether to replace all occurrences (default: `False`) |

## Returns

`tuple[str, int] | str`

Tuple of `(new_content, occurrences)` on success, or error message string

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/febd7744aa72c502d77495cacb79f2d656fc7fd0/libs/deepagents/deepagents/backends/utils.py#L764)
