---
title: "Jigsawstack prompt engine integration"
description: "Integrate with the Jigsawstack prompt engine LLM using LangChain JavaScript."
source: "https://docs.langchain.com/oss/javascript/integrations/llms/jigsawstack"
category: "docs"
tags: [docs, javascript, integrations, llms, jigsawstack]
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

# Jigsawstack prompt engine integration

> Integrate with the Jigsawstack prompt engine LLM using LangChain JavaScript.

LangChain.js supports calling JigsawStack [Prompt Engine](https://docs.jigsawstack.com/api-reference/prompt-engine/run-direct) LLMs.

## Setup

* Set up an [account](https://jigsawstack.com/dashboard) (Get started for free)
* Create and retrieve your [API key](https://jigsawstack.com/dashboard)

## Credentials

```bash
export JIGSAWSTACK_API_KEY="your-api-key"
```

## Usage

> [!TIP]
>
> See [this section for general instructions on installing LangChain packages](../../langchain/install.md).

**npm**

```bash
npm install @langchain/jigsawstack
```

```ts
import { JigsawStackPromptEngine } from "@langchain/jigsawstack";

export const run = async () => {
  const model = new JigsawStackPromptEngine();
  const res = await model.invoke(
    "Tell me about the leaning tower of pisa?\nAnswer:"
  );
  console.log({ res });
};
```

## Related

* [Models guide](../../langchain/models.md)

***

[Connect these docs](../../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/llms/jigsawstack.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
