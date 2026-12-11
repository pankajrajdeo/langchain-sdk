---
title: "Alibaba cloud integrations"
description: "Integrate with Alibaba cloud using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/providers/alibaba_cloud"
category: "docs"
tags: [docs, integrations, providers, alibaba_cloud]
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

# Alibaba cloud integrations

> Integrate with Alibaba cloud using LangChain Python.

> [Alibaba Group Holding Limited (Wikipedia)](https://en.wikipedia.org/wiki/Alibaba_Group), or `Alibaba`
> (Chinese: 阿里巴巴), is a Chinese multinational technology company specializing in e-commerce, retail,
> Internet, and technology.
>
> [Alibaba Cloud (Wikipedia)](https://en.wikipedia.org/wiki/Alibaba_Cloud), also known as `Aliyun`
> (Chinese: 阿里云; pinyin: Ālǐyún; lit. 'Ali Cloud'), is a cloud computing company, a subsidiary
> of `Alibaba Group`. `Alibaba Cloud` provides cloud computing services to online businesses and
> Alibaba's own e-commerce ecosystem.

## Chat models

### Qwen QwQ chat

See [installation instructions and a usage example](../chat/qwq.md)

```python
from langchain_qwq import ChatQwQ
```

### Qwen model chat

See [installation instructions and a usage example](../chat/qwen.md)

```python
from langchain_qwq import ChatQwen
```

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/providers/alibaba_cloud.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
