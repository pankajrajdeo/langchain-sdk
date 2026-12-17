---
title: "get_state_history"
description: "View source on GitHub"
source: "https://reference.langchain.com/python/langgraph/pregel/protocol/PregelProtocol/get_state_history"
category: "reference"
tags: [reference, langgraph, pregel, protocol, pregelprotocol, get_state_history]
---

# get_state_history

> **Method** in `langgraph`

📖 [View in docs](https://reference.langchain.com/python/langgraph/pregel/protocol/PregelProtocol/get_state_history)

## Signature

```python
get_state_history(
    self,
    config: RunnableConfig,
    *,
    filter: dict[str, Any] | None = None,
    before: RunnableConfig | None = None,
    limit: int | None = None,
) -> Iterator[StateSnapshot]
```

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/7e673f6171dc7550f0b357f24ac5dcb645ed4c62/libs/langgraph/langgraph/pregel/protocol.py#L56)
