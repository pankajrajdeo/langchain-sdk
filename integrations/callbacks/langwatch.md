---
title: "LangWatch"
description: "Integrate with the LangChainTracer callback using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/callbacks/langwatch"
category: "docs"
tags: [docs, integrations, callbacks, langwatch]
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

# LangWatch

> Integrate with the LangChainTracer callback using LangChain Python.

## Overview

[LangWatch](https://langwatch.ai/docs/integration/python/integrations/langchain) records LangChain model calls, chains, and tool calls as trace spans. Use its callback handler to inspect these operations in your LangWatch project.

## Install and configure

Install the SDK and LangChain. LangWatch requires Python 3.11 or later, up to 3.14:

```shell
pip install langwatch langchain
```

Set `LANGWATCH_API_KEY` in your environment to your LangWatch project API key. The SDK reads this environment variable by default.

## Attach the callback

To trace an existing agent or chain:

1. Import `langwatch` and call `langwatch.setup()` before running your application.
2. Decorate the function that invokes your agent or chain with `@langwatch.trace()` to create a parent trace.
3. Inside that function, call `langwatch.get_current_trace().get_langchain_callback()` to obtain the `LangChainTracer` callback handler.
4. Include the handler in the `callbacks` list of the `RunnableConfig` passed to your agent or chain invocation.

The handler captures model, chain, and tool events as spans within the parent trace. Open your LangWatch project to inspect the recorded trace.

For a complete application example, see the [LangWatch Python LangChain guide](https://langwatch.ai/docs/integration/python/integrations/langchain).

## See also

* [LangWatch on PyPI](https://pypi.org/project/langwatch/)
* [LangWatch source](https://github.com/langwatch/langwatch)

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/callbacks/langwatch.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
