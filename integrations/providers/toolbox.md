---
title: "Mcp toolbox integrations"
description: "Integrate with Mcp toolbox using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/providers/toolbox"
category: "docs"
tags: [docs, integrations, providers, toolbox]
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

# Mcp toolbox integrations

> Integrate with Mcp toolbox using LangChain Python.

The [MCP Toolbox](https://mcp-toolbox.dev/documentation/introduction/) in LangChain allows you to equip an agent with a set of tools. When the agent receives a query, it can intelligently select and use the most appropriate tool provided by MCP Toolbox to fulfill the request.

## What is it?

MCP Toolbox is essentially a container for your tools. Think of it as a multi-tool device for your agent; it can hold any tools you create. The agent then decides which specific tool to use based on the user's input.

This is particularly useful when you have an agent that needs to perform a variety of tasks that require different capabilities.

## Installation

To get started, you'll need to install the necessary package:

**pip**

```bash
pip install toolbox-langchain
```

**uv**

```bash
uv add toolbox-langchain
```

## Tutorial

For a complete, step-by-step guide on how to create, configure, and use MCP Toolbox with your agents, please refer to our detailed Jupyter notebook tutorial.

**[➡️ View the full tutorial here](../tools/mcp_toolbox.md)**.

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/providers/toolbox.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
