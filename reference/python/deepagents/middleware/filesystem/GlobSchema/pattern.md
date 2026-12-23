---
title: "pattern"
description: "View source on GitHub"
source: "https://reference.langchain.com/python/deepagents/middleware/filesystem/GlobSchema/pattern"
category: "reference"
tags: [reference, deepagents, middleware, filesystem, globschema, pattern]
---

# pattern

> **Attribute** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/middleware/filesystem/GlobSchema/pattern)

## Signature

```python
pattern: str = Field(description="Glob pattern to match files (e.g., '*.py', '**/*.py', '/subdir/**/*.md'). A pattern without '/' matches the file name at any depth; a pattern containing '/' matches the search-root-relative path; a leading '/' anchors to the search root ('/*.py' matches only top-level files). Wildcards never match a leading dot, so write the dot to reach such names ('.env', '.github/**/*.yml'), and prefer the bare form '*.py' over '**/*.py' -- '**' will not descend into dot-directories like '.github'.")
```

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/a24a2dd8022bd6a37ed6aab753b13e1b724b0a66/libs/deepagents/deepagents/middleware/filesystem.py#L1557)
