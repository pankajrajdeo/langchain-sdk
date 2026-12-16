---
title: "parse_result"
description: "Parse a list of candidate model Generation objects into a specific format."
source: "https://reference.langchain.com/python/langchain-core/output_parsers/base/BaseOutputParser/parse_result"
category: "reference"
tags: [reference, langchain-core, output_parsers, base, baseoutputparser, parse_result]
---

# parse_result

> **Method** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/output_parsers/base/BaseOutputParser/parse_result)

Parse a list of candidate model `Generation` objects into a specific format.

The return value is parsed from only the first `Generation` in the result, which
is assumed to be the highest-likelihood `Generation`.

## Signature

```python
parse_result(
    self,
    result: list[Generation],
    *,
    partial: bool = False,
) -> T
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `result` | `list[Generation]` | Yes | A list of `Generation` to be parsed.  The `Generation` objects are assumed to be different candidate outputs for a single model input. |
| `partial` | `bool` | No | Whether to parse the output as a partial result.  This is useful for parsers that can parse partial results. (default: `False`) |

## Returns

`T`

Structured output.

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/7f785342578c8a3b0353fdf2fa25438c57c8f84c/libs/core/langchain_core/output_parsers/base.py#L249)
