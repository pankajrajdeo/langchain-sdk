---
title: "TextLoader integration"
description: "Integrate with the TextLoader document loader using LangChain JavaScript."
source: "https://docs.langchain.com/oss/javascript/integrations/document_loaders/file_loaders/text"
category: "docs"
tags: [docs, javascript, integrations, document_loaders, file_loaders, text]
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

# TextLoader integration

> Integrate with the TextLoader document loader using LangChain JavaScript.

> [!TIP]
>
> **Compatibility**: Only available on Node.js.

This notebook provides a quick overview for getting started with `TextLoader` [document loaders](../../document_loaders.md). For detailed documentation of all `TextLoader` features and configurations head to the [API reference](https://reference.langchain.com/javascript/langchain-core/document_loaders/base/BaseDocumentLoader).

## Overview

### Integration details

| Class | Package | Compatibility | Local | PY support |
| :- | :- | :-: | :-: | :-: |
| [`TextLoader`](https://reference.langchain.com/javascript/langchain-core/document_loaders/base/BaseDocumentLoader) | [langchain](https://www.npmjs.com/package/langchain) | Node-only | ✅ | ❌ |

## Setup

To access `TextLoader` document loader you'll need to install the `langchain` package.

### Installation

The LangChain TextLoader integration lives in the `langchain` package:

**npm**

```bash
npm install langchain
```

**yarn**

```bash
yarn add langchain
```

**pnpm**

```bash
pnpm add langchain
```

## Instantiation

Now we can instantiate our model object and load documents:

```typescript
import { TextLoader } from "@langchain/classic/document_loaders/fs/text"

const loader = new TextLoader("../../../../../../examples/src/document_loaders/example_data/example.txt")
```

## Load

```typescript
const docs = await loader.load()
docs[0]
```

```javascript
Document {
  pageContent: 'Foo\nBar\nBaz\n\n',
  metadata: {
    source: '../../../../../../examples/src/document_loaders/example_data/example.txt'
  },
  id: undefined
}
```

```typescript
console.log(docs[0].metadata)
```

```javascript
{
  source: '../../../../../../examples/src/document_loaders/example_data/example.txt'
}
```

***

## API reference

For detailed documentation of all `TextLoader` features and configurations head to the [API reference](https://reference.langchain.com/javascript/langchain-core/document_loaders/base/BaseDocumentLoader).

***

[Connect these docs](../../../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/document_loaders/file_loaders/text.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
