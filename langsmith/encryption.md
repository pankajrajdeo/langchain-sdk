---
title: "Encryption at rest"
description: "Choose between built-in AES encryption and custom encryption handlers for Agent Server data."
source: "https://docs.langchain.com/langsmith/encryption"
category: "docs"
tags: [docs, langsmith, encryption]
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

# Encryption at rest

> Choose between built-in AES encryption and custom encryption handlers for Agent Server data.

Agent Server supports two approaches to application-level encryption at rest. Use built-in AES encryption unless you need per-tenant keys or an external key management system.

## Choose an encryption approach

> [card] [Built-in AES encryption](aes-encryption.md)
>
> Recommended for most deployments. Configure an AES key to encrypt checkpoint data and selected JSON fields. Supports lazy key rotation.

> [card] [Custom encryption](custom-encryption.md)
>
> Use only when built-in AES does not meet your requirements. Supports per-tenant keys and external key management systems through custom handlers.

Choose [built-in AES encryption](aes-encryption.md) if you need:

* One encryption key for the deployment
* Key rotation
* Selective encryption of JSON fields

Choose [custom encryption](custom-encryption.md) only if you need:

* Different encryption keys for different tenants
* An external key management system
* Custom encryption logic or audit behavior

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/encryption.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
