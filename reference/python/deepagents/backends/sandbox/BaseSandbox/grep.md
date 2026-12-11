---
title: "grep"
description: "Search file contents for a literal string using grep -F."
source: "https://reference.langchain.com/python/deepagents/backends/sandbox/BaseSandbox/grep"
category: "reference"
tags: [reference, deepagents, backends, sandbox, basesandbox, grep]
---

# grep

> **Method** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/backends/sandbox/BaseSandbox/grep)

Search file contents for a literal string using `grep -F`.

## Signature

```python
grep(
    self,
    pattern: str,
    path: str | None = None,
    glob: str | None = None,
    *,
    max_count: int | None = None,
    ignore_case: bool = False,
) -> GrepResult
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pattern` | `str` | Yes | Literal string to search for (not a regex). |
| `path` | `str \| None` | No | Directory or file to search in.  Defaults to `"."`. (default: `None`) |
| `glob` | `str \| None` | No | Optional glob to restrict the search. Patterns without a `/` (e.g. `'*.py'`) match basenames at any depth via `grep --include`; patterns containing a `/` (e.g. `'src/**/*.py'`) match the search-root-relative path via an in-process Python glob. (default: `None`) |
| `max_count` | `int \| None` | No | Optional total cap on returned matches across all files. `None` returns every match; an int stops the search once the cap is reached and flags the result with `truncated=True`. (default: `None`) |
| `ignore_case` | `bool` | No | Match case-insensitively (`-i` for ripgrep and GNU grep, `str.casefold` on the path-glob route). (default: `False`) |

## Returns

`GrepResult`

`GrepResult` with a list of `GrepMatch` dicts, or `error` on failure.

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/fcd20d61f2fee5c66257378e66e52e8aac9a3de8/libs/deepagents/deepagents/backends/sandbox.py#L2068)
