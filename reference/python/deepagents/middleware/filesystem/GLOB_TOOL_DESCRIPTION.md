---
title: "GLOB_TOOL_DESCRIPTION"
description: "View source on GitHub"
source: "https://reference.langchain.com/python/deepagents/middleware/filesystem/GLOB_TOOL_DESCRIPTION"
category: "reference"
tags: [reference, deepagents, middleware, filesystem, glob_tool_description]
---

# GLOB_TOOL_DESCRIPTION

> **Attribute** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/middleware/filesystem/GLOB_TOOL_DESCRIPTION)

## Signature

```python
GLOB_TOOL_DESCRIPTION = 'Find files matching a glob pattern, returning absolute paths. Directory-only patterns like `src/**/` return no files; use `src/**` instead.\n\nSupports `*` (any characters within a path segment), `**` (any directories), `?` (single character), `[abc]` (one character from a set), and `{a,b}` (alternatives), e.g. `*.py`, `src/**/*.py`, `*.{yml,yaml}`.\n\nA pattern without `/` matches the file name at any depth under the search root (`*.py` matches `src/app/main.py`). A pattern containing `/` matches the search-root-relative path (`src/**/*.py`). A leading `/` anchors to the search root (`/*.py` matches only top-level Python files).\n\nTo match a leading dot, start the pattern segment with a literal dot. Use `.env` or `.*env` to find `.env`; `*.env` only finds names like `prod.env`. Because `**` will not descend into dot-directories, the bare form `*.yml` is *broader* than `**/*.yml` and is usually what you want. Use `.github/**/*.yml` to search explicitly inside `.github`.'
```

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/e01fa8682445afd1c7a383612f45fb20a25c6f33/libs/deepagents/deepagents/middleware/filesystem.py#L1719)
