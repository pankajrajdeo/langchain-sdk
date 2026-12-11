---
title: "AWS integrations"
description: "Integrate with AWS using LangChain JavaScript."
source: "https://docs.langchain.com/oss/javascript/integrations/providers/aws"
category: "docs"
tags: [docs, javascript, integrations, providers, aws]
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

# AWS integrations

> Integrate with AWS using LangChain JavaScript.

All functionality related to the [Amazon AWS](https://aws.amazon.com/) platform.

## Chat models

### Bedrock Converse

See a [usage example](../chat/bedrock_converse.md).

```typescript
import { ChatBedrockConverse } from "@langchain/aws";
```

## Text embedding models

### Bedrock

See a [usage example](../embeddings/bedrock.md).

```typescript
import { BedrockEmbeddings } from "@langchain/aws";
```

## Retrievers

### Knowledge bases for Amazon Bedrock

See a [usage example](../retrievers/bedrock-knowledge-bases.md).

```typescript
import { AmazonKnowledgeBaseRetriever } from "@langchain/aws";
```

***

[Connect these docs](../../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/providers/aws.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
