---
title: "agrep"
description: "Async version of grep, with optional surrounding context lines."
source: "https://reference.langchain.com/python/deepagents/backends/filesystem/FilesystemBackend/agrep"
category: "reference"
tags: [reference, deepagents, backends, filesystem, filesystembackend, agrep]
---

# agrep

> **Method** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/backends/filesystem/FilesystemBackend/agrep)

Async version of `grep`, with optional surrounding context lines.

As in the base `agrep`, the async timeout bounds how long the caller
waits; it does not stop the worker thread spawned by `asyncio.to_thread`.

## Signature

```python
agrep(
    self,
    pattern: str,
    path: str | None = None,
    glob: str | None = None,
    *,
    max_count: int | None = None,
    context_lines: int = 0,
    ignore_case: bool = False,
) -> GrepResult
```

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/fcd20d61f2fee5c66257378e66e52e8aac9a3de8/libs/deepagents/deepagents/backends/filesystem.py#L878)
