---
title: "Privy integrations"
description: "Integrate with Privy using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/providers/privy"
category: "docs"
tags: [docs, integrations, providers, privy]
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

# Privy integrations

> Integrate with Privy using LangChain Python.

[Privy](https://privy.io) is powerful wallet infrastructure for AI agents, built for scale.

Give agents a tool to:

* Automatically create and manage wallets
* Make payments in a variety of digital assets, including stablecoins
* Sign messages and transactions
* Query wallet balances and addresses

### How it works

Privy provides wallet infrastructure that removes the complexity of blockchain interactions:

1. Give your agent a powerful modular wallet
2. Secure your agent's assets with transaction policies
3. Make payments with speed

## Installation and setup

Check out the [tool documentation](../tools/privy.md) to see how to set up and install Privy.

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/providers/privy.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
