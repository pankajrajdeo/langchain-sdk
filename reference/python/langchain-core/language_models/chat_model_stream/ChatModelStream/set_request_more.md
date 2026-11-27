---
title: "set_request_more"
description: "Set the pull callback on this stream and all its projections."
source: "https://reference.langchain.com/python/langchain-core/language_models/chat_model_stream/ChatModelStream/set_request_more"
category: "reference"
tags: [reference, langchain-core, language_models, chat_model_stream, chatmodelstream, set_request_more]
---

# set_request_more

> **Method** in `langchain_core`

📖 [View in docs](https://reference.langchain.com/python/langchain-core/language_models/chat_model_stream/ChatModelStream/set_request_more)

Set the pull callback on this stream and all its projections.

Used by langgraph's `GraphRunStream._wire_request_more` to
connect the shared graph pump.

## Signature

```python
set_request_more(
    self,
    cb: Callable[[], bool],
) -> None
```

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/a2d98c255a705e577019bd7b747c5073747e25b5/libs/core/langchain_core/language_models/chat_model_stream.py#L1269)
