---
title: "DEFAULT_VALIDATOR_MAPPING"
description: "View source on GitHub"
source: "https://reference.langchain.com/python/langchain-core/prompts/string/DEFAULT_VALIDATOR_MAPPING"
category: "reference"
tags: [reference, langchain-core, prompts, string, default_validator_mapping]
---

# DEFAULT_VALIDATOR_MAPPING

> **Attribute** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/prompts/string/DEFAULT_VALIDATOR_MAPPING)

## Signature

```python
DEFAULT_VALIDATOR_MAPPING: dict[str, Callable[[str, list[str]], None]] = {'f-string': formatter.validate_input_variables, 'jinja2': validate_jinja2}
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/4ff349f6f030ec4b6aefb0813f65077980d0b283/libs/core/langchain_core/prompts/string.py#L216)
