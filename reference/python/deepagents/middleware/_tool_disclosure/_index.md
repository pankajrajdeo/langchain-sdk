---
title: "reference/python/deepagents/middleware/_tool_disclosure"
description: "Index of 12 pages and 1 subdirectory under reference/python/deepagents/middleware/_tool_disclosure."
category: "index"
tags: [index, reference, python, deepagents, middleware, tool_disclosure]
---

# reference/python/deepagents/middleware/_tool_disclosure

12 pages here, 17 pages including subdirectories.

## Directories

- [ToolDisclosure/](ToolDisclosure/_index.md) - 5 pages

## Files

- [DEFER_LOADING](DEFER_LOADING.md) - Tool extras key (and provider field) that withholds a tool's schema until searched for.
- [ToolBlock](ToolBlock.md) - A provider-native content block that makes one tool callable from its position on.
- [ToolDisclosure](ToolDisclosure.md) - The tools one model call discloses mid-conversation, and where each is anchored.
- [bind_disclosures](bind_disclosures.md) - Return request_tools with deferred disclosures undeferred and added ones appended.
- [discard_rejected_schemas](discard_rejected_schemas.md) - Withhold each disclosed tool whose schema model's provider rejects, failing the whole request.
- [disclose_tools](disclose_tools.md) - Return request disclosing disclosure's tools.
- [inline_block_builder](inline_block_builder.md) - Return how model is given a tool mid-conversation, or None if it can't be.
- [insert_disclosures](insert_disclosures.md) - Insert one SystemMessage per insertion point, carrying the tools anchored there.
- [insertion_point](insertion_point.md) - Index after the anchor's tool-result batch and any follow-ups queued behind it.
- [logger](logger.md) - View source on GitHub
- [tool_name](tool_name.md) - Return a bound tool's name, whether it is a BaseTool or a provider dict.
- [unwrap_bound](unwrap_bound.md) - Return the chat model inside model.bind(...) or model.with_config(...).
