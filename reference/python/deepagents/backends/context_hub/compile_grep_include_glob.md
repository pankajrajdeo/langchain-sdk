---
title: "compile_grep_include_glob"
description: "Compile a grep include-glob into a matcher with ripgrep-like semantics."
source: "https://reference.langchain.com/python/deepagents/backends/context_hub/compile_grep_include_glob"
category: "reference"
tags: [reference, deepagents, backends, context_hub, compile_grep_include_glob]
---

# compile_grep_include_glob

> **Function** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/backends/utils/compile_grep_include_glob)

Compile a grep include-glob into a matcher with ripgrep-like semantics.

Defines matching for backend `glob()` and for `grep(..., glob=...)` when
filtering in Python. The native ripgrep path applies its own include filter,
which can differ for leading dots and ignore files:

- Patterns without a `/` match the basename at any depth.

    Example: `*.py` matches `src/app/main.py`.
- Patterns containing a `/` match the path relative to the grep search
    root, with `**` support.

    Example: `src/**/*.py` matches `src/app/main.py`.
- A leading `/` anchors the pattern to the search root; it narrows the match
    rather than widening it.

    Example: `/*.py` matches `top.py` but not `src/app/main.py`.

A wildcard at the start of a pattern segment does not match a leading dot
(no `DOTMATCH`), so `*` does not match `.env`, and `**` will not descend
into dot-directories. A bare pattern is therefore *broader* than its `**/`
form: `*.yml` matches `.github/workflows/ci.yml`, while `**/*.yml` does not.

To match a leading dot, start the pattern segment with a literal dot.
For example, `*.env` matches `prod.env`, but use `.env` or `.*env` to
match `.env`.

Exclusion/negation patterns (a leading `!`) are not supported: the `!` is
treated literally rather than inverting the match, so results for such
patterns can diverge from `rg --glob '!...'`.

This is the single source of truth for both `grep(..., glob=...)` and
backend `glob()`.

## Signature

```python
compile_grep_include_glob(
    pattern: str,
) -> Callable[[str], bool]
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pattern` | `str` | Yes | Glob include pattern. |

## Returns

`Callable[[str], bool]`

Predicate accepting a search-root-relative POSIX path; returns True when

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/e01fa8682445afd1c7a383612f45fb20a25c6f33/libs/deepagents/deepagents/backends/utils.py#L251)
