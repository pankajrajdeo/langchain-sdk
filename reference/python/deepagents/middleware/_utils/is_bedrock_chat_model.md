---
title: "is_bedrock_chat_model"
description: "Return whether model is a langchain_aws Bedrock chat model."
source: "https://reference.langchain.com/python/deepagents/middleware/_utils/is_bedrock_chat_model"
category: "reference"
tags: [reference, deepagents, middleware, utils, is_bedrock_chat_model]
---

# is_bedrock_chat_model

> **Function** in `deepagents`

📖 [View in docs](https://reference.langchain.com/python/deepagents/middleware/_utils/is_bedrock_chat_model)

Return whether `model` is a `langchain_aws` Bedrock chat model.

Reads `sys.modules` rather than importing `langchain_aws`: an instance of
`ChatBedrock` or `ChatBedrockConverse` implies its module is loaded, and
importing it eagerly would pull in `boto3`/`botocore` even when unused.

## Signature

```python
is_bedrock_chat_model(
    model: object,
) -> bool
```

---

[View source on GitHub](https://github.com/langchain-ai/deepagents/blob/e01fa8682445afd1c7a383612f45fb20a25c6f33/libs/deepagents/deepagents/middleware/_utils.py#L59)
