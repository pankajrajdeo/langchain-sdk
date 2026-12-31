---
title: "Store integrations"
description: "Integrate with stores using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/stores"
category: "docs"
tags: [docs, integrations, stores]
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

# Store integrations

> Integrate with stores using LangChain Python.

## Overview

LangChain provides a key-value store interface for storing and retrieving data by key. The key-value store interface in LangChain is primarily used for caching [embeddings](embeddings.md).

## Interface

All [`BaseStores`](https://reference.langchain.com/python/langchain-core/stores/BaseStore) support the following interface:

* `mget(key: Sequence[str]) -> List[Optional[bytes]]`: get the contents of multiple keys, returning `None` if the key does not exist
* `mset(key_value_pairs: Sequence[Tuple[str, bytes]]) -> None`: set the contents of multiple keys
* `mdelete(key: Sequence[str]) -> None`: delete multiple keys
* `yield_keys(prefix: Optional[str] = None) -> Iterator[str]`: yield all keys in the store, optionally filtering by a prefix

> [!NOTE]
>
> Base stores are designed to work **multiple** key-value pairs at once for efficiency. This saves on network round-trips and may allow for more efficient batch operations in the underlying store.

## Built-in stores for local development

> [card] [InMemoryByteStore](stores/in_memory.md)

> [card] [LocalFileStore](stores/file_system.md)

## Custom stores

You can also implement your own custom store by extending the [`BaseStore`](https://reference.langchain.com/python/langchain-core/stores/BaseStore) class. See the [store interface documentation](https://reference.langchain.com/python/langchain-core/stores/BaseStore) for more details.

## All key-value stores

| Integration | Downloads |
| :- | :- |
| [`AstraDBByteStore`](stores/astradb.md) | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-astradb/month)](https://pypi.org/project/langchain-astradb/) |
| [`ElasticsearchEmbeddingsCache`](stores/elasticsearch.md) | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-elasticsearch/month)](https://pypi.org/project/langchain-elasticsearch/) |
| [`OpenVikingStore`](stores/openviking.md) | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-openviking/month)](https://pypi.org/project/langchain-openviking/) |
| [`Setrya`](https://github.com/davidahma/setrya/blob/v1.2.0/docs/langgraph-integration.md) | [  ![Downloads per month](https://static.pepy.tech/badge/setrya/month)](https://pypi.org/project/setrya/) |
| [`MemtomemHybridStore`](https://github.com/memtomem/memtomem/blob/main/docs/guides/langgraph-hybrid-store.md) | [  ![Downloads per month](https://static.pepy.tech/badge/memtomem/month)](https://pypi.org/project/memtomem/) |
| [`M3Store`](https://github.com/skynetcmd/m3-memory/blob/main/docs/integrations/LANGCHAIN.md) | [  ![Downloads per month](https://static.pepy.tech/badge/m3-memory/month)](https://pypi.org/project/m3-memory/) |
| [`OliviaDBStore`](https://docs.olivia-db.com/latest/framework-adapters/) | [  ![Downloads per month](https://static.pepy.tech/badge/oliviadb-langgraph/month)](https://pypi.org/project/oliviadb-langgraph/) |
| [`LoomStore`](https://github.com/ClickHouse/loom/blob/main/docs/features/integrations/frameworks.md#langgraph) | [  ![Downloads per month](https://static.pepy.tech/badge/clickhouse-loom/month)](https://pypi.org/project/clickhouse-loom/) |
| [`HindsightStore`](https://docs.hindsight.vectorize.io/sdks/integrations/langgraph) | [  ![Downloads per month](https://static.pepy.tech/badge/hindsight-langgraph/month)](https://pypi.org/project/hindsight-langgraph/) |
| [`MirabaseStore`](https://github.com/mirabase/mirabase/blob/main/docs/integrations/langgraph.md) | [  ![Downloads per month](https://static.pepy.tech/badge/mirabase-langgraph/month)](https://pypi.org/project/mirabase-langgraph/) |
| [`CockroachDBStore`](https://cockroachdb.github.io/langchain-cockroachdb/guides/long-term-memory/) | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-cockroachdb/month)](https://pypi.org/project/langchain-cockroachdb/) |
| [`OmemStore`](https://infrastructure.omem-cloud.com/docs) | [  ![Downloads per month](https://static.pepy.tech/badge/omem-infrastructure/month)](https://pypi.org/project/omem-infrastructure/) |
| [`MemtomemPipelineStore`](https://github.com/memtomem/memtomem/blob/main/packages/langchain-memtomem/README.md) | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-memtomem/month)](https://pypi.org/project/langchain-memtomem/) |
| [`BigtableByteStore`](stores/bigtable.md) | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-google-bigtable/month)](https://pypi.org/project/langchain-google-bigtable/) |
| [`XNSByteStore`](https://docs.xns.tech) | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-xns/month)](https://pypi.org/project/langchain-xns/) |
| [`PostgresStore`](https://skamalj.github.io/agentstate-reducer/langgraph/stores/) | [  ![Downloads per month](https://static.pepy.tech/badge/langgraph-store-postgres/month)](https://pypi.org/project/langgraph-store-postgres/) |
| [`DynamoDBStore`](https://skamalj.github.io/agentstate-reducer/langgraph/stores/) | [  ![Downloads per month](https://static.pepy.tech/badge/langgraph-store-dynamodb/month)](https://pypi.org/project/langgraph-store-dynamodb/) |
| [`LithtrixStore`](https://docs.lithtrix.ai/integrations/langgraph) | [  ![Downloads per month](https://static.pepy.tech/badge/lithtrix-langgraph/month)](https://pypi.org/project/lithtrix-langgraph/) |
| [`PalaceStore`](https://github.com/palacememory/langgraph-store-palace#readme) | [  ![Downloads per month](https://static.pepy.tech/badge/langgraph-store-palace/month)](https://pypi.org/project/langgraph-store-palace/) |
| [`PplStore`](https://github.com/ppl-crm/ppl-memory) | [  ![Downloads per month](https://static.pepy.tech/badge/ppl-memory/month)](https://pypi.org/project/ppl-memory/) |
| [`QdrantStore`](https://pypi.org/project/langgraph-store-qdrant/) | [  ![Downloads per month](https://static.pepy.tech/badge/langgraph-store-qdrant/month)](https://pypi.org/project/langgraph-store-qdrant/) |
| [`SaihmStore`](https://github.com/SAIHM-Admin/saihm-adapters#agent-frameworks) | [  ![Downloads per month](https://static.pepy.tech/badge/saihm-adapters/month)](https://pypi.org/project/saihm-adapters/) |
| [`CosmosDBStore`](https://skamalj.github.io/agentstate-reducer/langgraph/stores/) | [  ![Downloads per month](https://static.pepy.tech/badge/langgraph-store-cosmosdb/month)](https://pypi.org/project/langgraph-store-cosmosdb/) |
| [`FirestoreStore`](https://skamalj.github.io/agentstate-reducer/langgraph/stores/) | [  ![Downloads per month](https://static.pepy.tech/badge/langgraph-store-firestore/month)](https://pypi.org/project/langgraph-store-firestore/) |
| [`UpstashStore`](https://github.com/Tghez/langgraph-store-upstash) | [  ![Downloads per month](https://static.pepy.tech/badge/langgraph-store-upstash/month)](https://pypi.org/project/langgraph-store-upstash/) |
| [`InspeximusStore`](https://dancenitra.github.io/inspeximus/) | [  ![Downloads per month](https://static.pepy.tech/badge/langgraph-store-inspeximus/month)](https://pypi.org/project/langgraph-store-inspeximus/) |
| [`TypeDBStore`](https://typedb.com/docs) | [  ![Downloads per month](https://static.pepy.tech/badge/langgraph-store-typedb/month)](https://pypi.org/project/langgraph-store-typedb/) |
| [`InMemoryByteStore`](stores/in_memory.md) | N/A |
| [`LocalFileStore`](stores/file_system.md) | N/A |

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/stores/index.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
