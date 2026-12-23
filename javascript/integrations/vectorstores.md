---
title: "Vector store integrations"
description: "Integrate with vector stores using LangChain JavaScript."
source: "https://docs.langchain.com/oss/javascript/integrations/vectorstores"
category: "docs"
tags: [docs, javascript, integrations, vectorstores]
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

# Vector store integrations

> Integrate with vector stores using LangChain JavaScript.

## Overview

A [vector store](vectorstores.md) stores [embedded](embeddings.md) data and performs similarity search.

```mermaid
flowchart LR

    subgraph "📥 Indexing phase (store)"
        A[📄 Documents] --> B[🔢 Embedding model]
        B --> C[🔘 Embedding vectors]
        C --> D[(Vector store)]
    end

    subgraph "📤 Query phase (retrieval)"
        E[❓ Query text] --> F[🔢 Embedding model]
        F --> G[🔘 Query vector]
        G --> H[🔍 Similarity search]
        H --> D
        D --> I[📄 Top-k results]
    end

    classDef process fill:#E5F4FF,stroke:#006DDD,stroke-width:2px,color:#030710
    class A,B,C,D,E,F,G,H,I process
```

### Interface

LangChain provides a unified interface for vector stores, allowing you to:

* `addDocuments` - Add documents to the store.
* `delete` - Remove stored documents by ID.
* `similaritySearch` - Query for semantically similar documents.

This abstraction lets you switch between different implementations without altering your application logic.

### Initialization

Most vectorstores in LangChain accept an embedding model as an argument when initializing the vector store.

```typescript
import { OpenAIEmbeddings } from "@langchain/openai";
import { MemoryVectorStore } from "@langchain/classic/vectorstores/memory";

const embeddings = new OpenAIEmbeddings({
  model: "text-embedding-3-small",
});
const vectorStore = new MemoryVectorStore(embeddings);
```

### Adding documents

You can add documents to the vector store by using the `addDocuments` function.

```typescript
import { Document } from "@langchain/core/documents";
const document = new Document({
  pageContent: "Hello world",
});
await vectorStore.addDocuments([document]);
```

### Deleting documents

You can delete documents from the vector store by using the `delete` function.

```typescript
await vectorStore.delete({
  filter: {
    pageContent: "Hello world",
  },
});
```

### Similarity search

Issue a semantic query using `similaritySearch`, which returns the closest embedded documents:

```typescript
const results = await vectorStore.similaritySearch("Hello world", 10);
```

Many vector stores support parameters like:

* `k` — number of results to return
* `filter` — conditional filtering based on metadata

### Similarity metrics & indexing

Embedding similarity may be computed using:

* **Cosine similarity**
* **Euclidean distance**
* **Dot product**

Efficient search often employs indexing methods such as HNSW (Hierarchical Navigable Small World), though specifics depend on the vector store.

### Metadata filtering

Filtering by metadata (e.g., source, date) can refine search results:

```typescript
vectorStore.similaritySearch("query", 2, { source: "tweets" });
```

> [!NOTE]
>
> Support for metadata-based filtering varies between implementations.
> Check the documentation of your chosen vector store for details.

## Top integrations

**Select embedding model:**

> [accordion] OpenAI
>
> Install dependencies:
>
**npm**

```bash
> npm install @langchain/openai @langchain/core
```
>
**yarn**

```bash
> yarn add @langchain/openai @langchain/core
```
>
**pnpm**

```bash
> pnpm add @langchain/openai @langchain/core
```
>
> Add environment variables:
>
```bash
> OPENAI_API_KEY=your-api-key
```
>
> Instantiate the model:
>
```typescript
> import { OpenAIEmbeddings } from "@langchain/openai";
>
> const embeddings = new OpenAIEmbeddings({
>   model: "text-embedding-3-large"
> });
```

> [accordion] Azure
>
> Install dependencies
>
**npm**

```bash
> npm install @langchain/openai @langchain/core
```
>
**yarn**

```bash
> yarn add @langchain/openai @langchain/core
```
>
**pnpm**

```bash
> pnpm add @langchain/openai @langchain/core
```
>
> Add environment variables:
>
```bash
> AZURE_OPENAI_API_INSTANCE_NAME=<YOUR_INSTANCE_NAME>
> AZURE_OPENAI_API_KEY=<YOUR_KEY>
> AZURE_OPENAI_API_VERSION="2024-02-01"
```
>
> Instantiate the model:
>
```typescript
> import { AzureOpenAIEmbeddings } from "@langchain/openai";
>
> const embeddings = new AzureOpenAIEmbeddings({
>   azureOpenAIApiEmbeddingsDeploymentName: "text-embedding-ada-002"
> });
```

> [accordion] AWS
>
> Install dependencies:
>
**npm**

```bash
> npm i @langchain/aws
```
>
**yarn**

```bash
> yarn add @langchain/aws
```
>
**pnpm**

```bash
> pnpm add @langchain/aws
```
>
> Add environment variables:
>
```bash
> BEDROCK_AWS_REGION=your-region
```
>
> Instantiate the model:
>
```typescript
> import { BedrockEmbeddings } from "@langchain/aws";
>
> const embeddings = new BedrockEmbeddings({
>   model: "amazon.titan-embed-text-v1"
> });
```

> [accordion] Google Gemini
>
> Install dependencies:
>
**npm**

```bash
> npm i @langchain/google-genai
```
>
**yarn**

```bash
> yarn add @langchain/google-genai
```
>
**pnpm**

```bash
> pnpm add @langchain/google-genai
```
>
> Add environment variables:
>
```bash
> GOOGLE_API_KEY=your-api-key
```
>
> Instantiate the model:
>
```typescript
> import { GoogleGenerativeAIEmbeddings } from "@langchain/google-genai";
>
> const embeddings = new GoogleGenerativeAIEmbeddings({
>   model: "gemini-embedding-001"
> });
```

> [accordion] Gemini Enterprise Agent Platform
>
> Install dependencies:
>
**npm**

```bash
> npm i @langchain/google-vertexai
```
>
**yarn**

```bash
> yarn add @langchain/google-vertexai
```
>
**pnpm**

```bash
> pnpm add @langchain/google-vertexai
```
>
> Add environment variables:
>
```bash
> GOOGLE_APPLICATION_CREDENTIALS=credentials.json
```
>
> Instantiate the model:
>
```typescript
> import { VertexAIEmbeddings } from "@langchain/google-vertexai";
>
> const embeddings = new VertexAIEmbeddings({
>   model: "gemini-embedding-001"
> });
```

> [accordion] MistralAI
>
> Install dependencies:
>
**npm**

```bash
> npm install @langchain/mistralai @langchain/core
```
>
**yarn**

```bash
> yarn add @langchain/mistralai @langchain/core
```
>
**pnpm**

```bash
> pnpm add @langchain/mistralai @langchain/core
```
>
> Add environment variables:
>
```bash
> MISTRAL_API_KEY=your-api-key
```
>
> Instantiate the model:
>
```typescript
> import { MistralAIEmbeddings } from "@langchain/mistralai";
>
> const embeddings = new MistralAIEmbeddings({
>   model: "mistral-embed"
> });
```

> [accordion] Cohere
>
> Install dependencies:
>
**npm**

```bash
> npm i @langchain/cohere
```
>
**yarn**

```bash
> yarn add @langchain/cohere
```
>
**pnpm**

```bash
> pnpm add @langchain/cohere
```
>
> Add environment variables:
>
```bash
> COHERE_API_KEY=your-api-key
```
>
> Instantiate the model:
>
```typescript
> import { CohereEmbeddings } from "@langchain/cohere";
>
> const embeddings = new CohereEmbeddings({
>   model: "embed-english-v3.0"
> });
```

> [accordion] Ollama
>
> Install dependencies:
>
**npm**

```bash
> npm install @langchain/ollama @langchain/core
```
>
**yarn**

```bash
> yarn add @langchain/ollama @langchain/core
```
>
**pnpm**

```bash
> pnpm add @langchain/ollama @langchain/core
```
>
> Instantiate the model:
>
```typescript
> import { OllamaEmbeddings } from "@langchain/ollama";
>
> const embeddings = new OllamaEmbeddings({
>   model: "llama2",
>   baseUrl: "http://localhost:11434", // Default value
> });
```

> [accordion] Voyage AI
>
> Install dependencies:
>
**npm**

```bash
> npm install @langchain/mongodb @langchain/core
```
>
**yarn**

```bash
> yarn add @langchain/mongodb @langchain/core
```
>
**pnpm**

```bash
> pnpm add @langchain/mongodb @langchain/core
```
>
> Add environment variables:
>
```bash
> VOYAGE_API_KEY=your-api-key
```
>
> Instantiate the model:
>
```typescript
> import { VoyageEmbeddings } from "@langchain/mongodb";
>
> const embeddings = new VoyageEmbeddings({
>   model: "voyage-4"
> });
```

**Select vector store:**

> [accordion] Memory
>
```bash
> npm i langchain
```
>
**yarn**

```bash
> yarn add langchain
```
>
**pnpm**

```bash
> pnpm add langchain
```
>
```typescript
> import { MemoryVectorStore } from "@langchain/classic/vectorstores/memory";
>
> const vectorStore = new MemoryVectorStore(embeddings);
```

> [accordion] MongoDB
>
> > [tab] Manual embedding
> >
> > ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> > npm install @langchain/mongodb mongodb @langchain/core
> > ```
> >
> > ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> > yarn add @langchain/mongodb mongodb @langchain/core
> > ```
> >
> > ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> > pnpm add @langchain/mongodb mongodb @langchain/core
> > ```
> >
> > ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> > import { MongoDBAtlasVectorSearch } from "@langchain/mongodb"
> > import { MongoClient } from "mongodb";
> >
> > const client = new MongoClient(process.env.MONGODB_ATLAS_URI!);
> > const collection = client
> >   .db(process.env.MONGODB_ATLAS_DB_NAME)
> >   .collection(process.env.MONGODB_ATLAS_COLLECTION_NAME);
> >
> > const vectorStore = new MongoDBAtlasVectorSearch(embeddings, {
> >   collection,
> >   indexName: "vector_index",
> >   textKey: "text",
> >   embeddingKey: "embedding",
> > });
> > ```
>
> > [tab] Automated embedding
> >
> > ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> > npm install @langchain/mongodb mongodb @langchain/core
> > ```
> >
> > ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> > yarn add @langchain/mongodb mongodb @langchain/core
> > ```
> >
> > ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> > pnpm add @langchain/mongodb mongodb @langchain/core
> > ```
> >
> > ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> > import { MongoDBAtlasVectorSearch } from "@langchain/mongodb"
> > import { MongoClient } from "mongodb";
> >
> > const client = new MongoClient(process.env.MONGODB_ATLAS_URI!);
> > const collection = client
> >   .db(process.env.MONGODB_ATLAS_DB_NAME)
> >   .collection(process.env.MONGODB_ATLAS_COLLECTION_NAME);
> >
> > const vectorStore = new MongoDBAtlasVectorSearch({ collection });
> > ```

> [accordion] Pinecone
>
**npm**

```bash
> npm install @langchain/pinecone @langchain/core @pinecone-database/pinecone
```
>
**yarn**

```bash
> yarn add @langchain/pinecone @langchain/core @pinecone-database/pinecone
```
>
**pnpm**

```bash
> pnpm add @langchain/pinecone @langchain/core @pinecone-database/pinecone
```
>
```typescript
> import { PineconeStore } from "@langchain/pinecone";
> import { Pinecone as PineconeClient } from "@pinecone-database/pinecone";
>
> const pinecone = new PineconeClient();
> const vectorStore = new PineconeStore(embeddings, {
>   pineconeIndex,
>   maxConcurrency: 5,
> });
```

> [accordion] Redis
>
**npm**

```bash
> npm install @langchain/redis @langchain/core redis
```
>
**yarn**

```bash
> yarn add @langchain/redis @langchain/core redis
```
>
**pnpm**

```bash
> pnpm add @langchain/redis @langchain/core redis
```
>
```typescript
> import { RedisVectorStore } from "@langchain/redis";
>
> const vectorStore = new RedisVectorStore(embeddings, {
>   redisClient: client,
>   indexName: "langchainjs-testing",
> });
```

> [accordion] Qdrant
>
**npm**

```bash
> npm install @langchain/qdrant @langchain/core
```
>
**yarn**

```bash
> yarn add @langchain/qdrant @langchain/core
```
>
**pnpm**

```bash
> pnpm add @langchain/qdrant @langchain/core
```
>
```typescript
> import { QdrantVectorStore } from "@langchain/qdrant";
>
> const vectorStore = await QdrantVectorStore.fromExistingCollection(embeddings, {
>   url: process.env.QDRANT_URL,
>   collectionName: "langchainjs-testing",
> });
```

> [accordion] Oracle AI Database
>
**npm**

```bash
> npm i @oracle/langchain-oracledb @langchain/core
```
>
**yarn**

```bash
> yarn add @oracle/langchain-oracledb @langchain/core
```
>
**pnpm**

```bash
> pnpm add @oracle/langchain-oracledb @langchain/core
```
>
```typescript
> import oracledb from "oracledb";
> import { OracleEmbeddings, OracleVS } from "@oracle/langchain-oracledb";
>
> const connection = await oracledb.getConnection({
>   user: process.env.ORACLE_USER,
>   password: process.env.ORACLE_PASSWORD,
>   connectionString: process.env.ORACLE_DSN,
> });
>
> const embeddings = new OracleEmbeddings(connection, {
>   provider: "database",
>   model: process.env.DEMO_ONNX_MODEL ?? "DEMO_MODEL",
> });
>
> const vectorStore = new OracleVS(embeddings, {
>   client: connection,
>   tableName: "DEMO_VECTORS",
>   query: "Find support tickets mentioning service outages.",
>   distanceStrategy: "DOT",
> });
> await vectorStore.initialize();
```

> [accordion] Weaviate
>
**npm**

```bash
> npm install @langchain/weaviate @langchain/core weaviate-client
```
>
**yarn**

```bash
> yarn add @langchain/weaviate @langchain/core weaviate-client
```
>
**pnpm**

```bash
> pnpm add @langchain/weaviate @langchain/core weaviate-client
```
>
```typescript
> import { WeaviateStore } from "@langchain/weaviate";
>
> const vectorStore = new WeaviateStore(embeddings, {
>     client: weaviateClient,
>     indexName: "Langchainjs_test",
> });
```

LangChain.js integrates with a variety of vector stores. You can check out a full list below:

## All vector stores

| Vectorstore | Delete by ID | Filtering | Search by Vector | Search with score | Async | IDs in add Documents | Downloads |
| :- | :- | :- | :- | :- | :- | :- | :- |
| [`WeaviateStore`](vectorstores/weaviate.md) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/weaviate?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/weaviate) |
| [`PineconeStore`](vectorstores/pinecone.md) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/pinecone?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/pinecone) |
| [`MongoDBAtlasVectorSearch`](vectorstores/mongodb_atlas.md) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/mongodb?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/mongodb) |
| [`QdrantVectorStore`](vectorstores/qdrant.md) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/qdrant?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/qdrant) |
| [`RedisVectorStore`](vectorstores/redis.md) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/redis?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/redis) |
| [`OracleVS`](vectorstores/oracleai.md) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@oracle/langchain-oracledb?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@oracle/langchain-oracledb) |
| [`PGVectorStore`](vectorstores/pgvector.md) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/pgvector?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/pgvector) |
| [`Cloudflare vectorize`](vectorstores/cloudflare_vectorize.md) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/cloudflare?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/cloudflare) |
| [`Google cloud SQL for postgresql`](vectorstores/google_cloudsql_pg.md) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/google-cloud-sql-pg?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/google-cloud-sql-pg) |
| [`TurbopufferVectorStore`](vectorstores/turbopuffer.md) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/turbopuffer?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/turbopuffer) |
| [`Neo4jVectorStore`](vectorstores/neo4jvector.md) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/neo4j?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/neo4j) |
| [`Azure Cosmos DB for MongoDB vCore (deprecated)`](vectorstores/azure_cosmosdb_mongodb.md) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/azure-cosmosdb?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/azure-cosmosdb) |
| [`Azure Cosmos DB for NoSQL`](vectorstores/azure_cosmosdb_nosql.md) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/azure-cosmosdb?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/azure-cosmosdb) |
| [`Azure DocumentDB`](vectorstores/azure_documentdb.md) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/azure-cosmosdb?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/azure-cosmosdb) |
| [`YDB`](vectorstores/ydb.md) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@ydbjs/langchain?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@ydbjs/langchain) |
| [`SAP HANA Cloud Vector Engine`](vectorstores/sap_hanavector.md) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@sap/hana-langchain?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@sap/hana-langchain) |
| [`LambdaDB`](https://docs.lambdadb.ai/guides/get-started/quickstart) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@functional-systems/langchain-lambdadb?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@functional-systems/langchain-lambdadb) |
| [`RushDBVectorStore`](https://docs.rushdb.com/connect/langchain) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@rushdb/langchain?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@rushdb/langchain) |
| [`Infino`](https://infino.ai/docs) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@infino-ai/langchain-infino?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@infino-ai/langchain-infino) |
| [`langchain`](vectorstores/memory.md) | | | | | | | N/A |

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/vectorstores/index.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
