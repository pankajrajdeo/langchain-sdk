---
title: "Lunary"
description: "Integrate with the LunaryCallbackHandler callback using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/callbacks/lunary"
category: "docs"
tags: [docs, integrations, callbacks, lunary]
---

---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://docs.langchain.com/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.langchain.com/llms.txt
> Use this file to discover all available pages before exploring further.

# Lunary

> Integrate with the LunaryCallbackHandler callback using LangChain Python.

## Overview

[Lunary](https://docs.lunary.ai/integrations/langchain) records LangChain model calls and chains as traces. Attach `LunaryCallbackHandler` to an invocation to send its input and output to your Lunary project.

## Install and configure

Install the SDK and LangChain core:

```shell
pip install lunary langchain-core
```

Use a separate Lunary test project. Copy its project public key from **Settings > Keys** and set `LUNARY_PUBLIC_KEY` in your environment. Leave `LUNARY_PRIVATE_KEY` unset.

## Trace an invocation

This example uses a fixed-response chat model, so it does not require a model-provider API key. It sends the question and answer to Lunary and uses one log entry. The `test` metadata does not prevent storage.

```python
import os

from langchain_core.language_models.fake_chat_models import FakeListChatModel
from lunary import LunaryCallbackHandler

if not os.environ.get("LUNARY_PUBLIC_KEY") or os.environ.get("LUNARY_PRIVATE_KEY"):
    raise SystemExit("Set the project public key and unset LUNARY_PRIVATE_KEY for this check.")

model = FakeListChatModel(responses=["Oslo"])
reply = model.invoke(
    "Which city is Norway's capital?",
    config={
        "callbacks": [LunaryCallbackHandler()],
        "metadata": {
            "test": True,
            "model_name": "directory-check",
            "example": "langchain-first-call",
        },
    },
)
print(reply.content_blocks)
```

In **Logs > LLM**, look for `directory-check` with the sample question and the answer `Oslo`. A local reply does not confirm trace delivery. If the entry is missing, check your project key, filters, and SDK delivery errors.

## See also

* [Lunary LangChain guide](https://docs.lunary.ai/integrations/langchain)
* [Lunary on PyPI](https://pypi.org/project/lunary/)

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/callbacks/lunary.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
