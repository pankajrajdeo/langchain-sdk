---
title: "Dall-e integration"
description: "Integrate with the Dall-e tool using LangChain JavaScript."
source: "https://docs.langchain.com/oss/javascript/integrations/tools/dalle"
category: "docs"
tags: [docs, javascript, integrations, tools, dalle]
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

# Dall-e integration

> Integrate with the Dall-e tool using LangChain JavaScript.

```typescript
/* eslint-disable no-process-env */
import { DallEAPIWrapper } from "@langchain/openai";

const tool = new DallEAPIWrapper({
  n: 1, // Default
  model: "dall-e-3", // Default
  apiKey: process.env.OPENAI_API_KEY, // Default
});

const imageURL = await tool.invoke("a painting of a cat");

console.log(imageURL);
```

## Related

* Tool [conceptual guide](../../langchain/tools.md)
* Tool [how-to guides](../../langchain/tools.md)

***

[Connect these docs](../../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/tools/dalle.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
