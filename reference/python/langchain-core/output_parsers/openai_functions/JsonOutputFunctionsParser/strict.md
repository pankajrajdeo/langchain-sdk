---
title: "strict"
description: "Whether to allow non-JSON-compliant strings."
source: "https://reference.langchain.com/python/langchain-core/output_parsers/openai_functions/JsonOutputFunctionsParser/strict"
category: "reference"
tags: [reference, langchain-core, output_parsers, openai_functions, jsonoutputfunctionsparser, strict]
---

# strict

> **Attribute** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/output_parsers/openai_functions/JsonOutputFunctionsParser/strict)

Whether to allow non-JSON-compliant strings.

See: https://docs.python.org/3/library/json.html#encoders-and-decoders

Useful when the parsed output may include unicode characters or new lines.

## Signature

```python
strict: bool = False
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/a2d98c255a705e577019bd7b747c5073747e25b5/libs/core/langchain_core/output_parsers/openai_functions.py#L61)
