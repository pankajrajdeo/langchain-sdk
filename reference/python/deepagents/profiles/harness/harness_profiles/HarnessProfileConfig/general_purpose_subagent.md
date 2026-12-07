---
title: "general_purpose_subagent"
description: "Edits for the auto-added general-purpose subagent."
source: "https://reference.langchain.com/python/deepagents/profiles/harness/harness_profiles/HarnessProfileConfig/general_purpose_subagent"
category: "reference"
tags: [reference, deepagents, profiles, harness, harness_profiles, harnessprofileconfig, general_purpose_subagent]
---

# general_purpose_subagent

> **Attribute** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/profiles/harness/harness_profiles/HarnessProfileConfig/general_purpose_subagent)

Edits for the auto-added `general-purpose` subagent.

Unset is equivalent to passing a default-constructed
`GeneralPurposeSubagentProfile()` — the auto-added subagent runs with
its stock description and prompt.

Set `enabled` to `false` on a populated sub-profile to remove
the default `general-purpose` subagent. Pair that with no synchronous
subagents via `subagents=` on `create_deep_agent` and the `task` tool
is dropped too. Async subagents are unaffected.

## Signature

```python
general_purpose_subagent: GeneralPurposeSubagentProfile | None = None
```

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/1d7190f4b0456cc6205d535acfeb22d2a47e4d48/libs/deepagents/deepagents/profiles/harness/harness_profiles.py#L308)
