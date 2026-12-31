---
title: "Vector store integrations"
description: "Integrate with vector stores using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/vectorstores"
category: "docs"
tags: [docs, integrations, vectorstores]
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

> Integrate with vector stores using LangChain Python.

## Overview

A vector stores [embedded](embeddings.md) data and performs similarity search.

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

Integration components
Arrows show a typical retrieval flow. The highlighted component is the one this page covers.

### Typical retrieval flow

### Agent capabilities

### Execution and state

<a id="cockroachdb"></a>

### Interface

LangChain provides a unified interface for vector stores, allowing you to:

* `add_documents` - Add documents to the store.
* `delete` - Remove stored documents by ID.
* `similarity_search` - Query for semantically similar documents.

This abstraction lets you switch between different implementations without altering your application logic.

### Initialization

To initialize a vector store, provide it with an embedding model:

```python
from langchain_core.vectorstores import InMemoryVectorStore
vector_store = InMemoryVectorStore(embedding=SomeEmbeddingModel())
```

### Adding documents

Add [`Document`](https://reference.langchain.com/python/langchain-core/documents/base/Document) objects (holding `page_content` and optional metadata) like so:

```python
vector_store.add_documents(documents=[doc1, doc2], ids=["id1", "id2"])
```

### Deleting documents

Delete by specifying IDs:

```python
vector_store.delete(ids=["id1"])
```

### Similarity search

Issue a semantic query using `similarity_search`, which returns the closest embedded documents:

```python
similar_docs = vector_store.similarity_search("your query here")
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

```python
vector_store.similarity_search(
  "query",
  k=3,
  filter={"source": "tweets"}
)
```

> [!NOTE]
>
> Support for metadata-based filtering varies between implementations.
> Check the documentation of your chosen vector store for details.

## Top integrations

**Select embedding model:**

> [accordion] OpenAI
>
**pip**

```bash
> pip install -qU langchain-openai
```
>
**uv**

```bash
> uv add langchain-openai
```
>
```python
> import getpass
> import os
>
> if not os.environ.get("OPENAI_API_KEY"):
>   os.environ["OPENAI_API_KEY"] = getpass.getpass("Enter API key for OpenAI: ")
>
> from langchain_openai import OpenAIEmbeddings
>
> embeddings = OpenAIEmbeddings(model="text-embedding-3-large")
```

> [accordion] Azure
>
```bash
> pip install -qU langchain-azure-ai
```
>
```python
> import getpass
> import os
>
> if not os.environ.get("AZURE_OPENAI_API_KEY"):
>   os.environ["AZURE_OPENAI_API_KEY"] = getpass.getpass("Enter API key for Azure: ")
>
> from langchain_openai import AzureOpenAIEmbeddings
>
> embeddings = AzureOpenAIEmbeddings(
>     azure_endpoint=os.environ["AZURE_OPENAI_ENDPOINT"],
>     azure_deployment=os.environ["AZURE_OPENAI_DEPLOYMENT_NAME"],
>     openai_api_version=os.environ["AZURE_OPENAI_API_VERSION"],
> )
```

> [accordion] Google Gemini
>
```bash
> pip install -qU langchain-google-genai
```
>
```python
> import getpass
> import os
>
> if not os.environ.get("GOOGLE_API_KEY"):
>   os.environ["GOOGLE_API_KEY"] = getpass.getpass("Enter API key for Google Gemini: ")
>
> from langchain_google_genai import GoogleGenerativeAIEmbeddings
>
> embeddings = GoogleGenerativeAIEmbeddings(model="models/gemini-embedding-001")
```

> [accordion] Gemini Enterprise Agent Platform
>
```bash
> pip install -qU langchain-google-vertexai
```
>
```python
> from langchain_google_vertexai import VertexAIEmbeddings
>
> embeddings = VertexAIEmbeddings(model="text-embedding-005")
```

> [accordion] AWS
>
```bash
> pip install -qU langchain-aws
```
>
```python
> from langchain_aws import BedrockEmbeddings
>
> embeddings = BedrockEmbeddings(model_id="amazon.titan-embed-text-v2:0")
```

> [accordion] HuggingFace
>
```bash
> pip install -qU langchain-huggingface
```
>
```python
> from langchain_huggingface import HuggingFaceEmbeddings
>
> embeddings = HuggingFaceEmbeddings(model_name="sentence-transformers/all-mpnet-base-v2")
```

> [accordion] Ollama
>
```bash
> pip install -qU langchain-ollama
```
>
```python
> from langchain_ollama import OllamaEmbeddings
>
> embeddings = OllamaEmbeddings(model="nomic-embed-text")
```

> [accordion] Cohere
>
```bash
> pip install -qU langchain-cohere
```
>
```python
> import getpass
> import os
>
> if not os.environ.get("COHERE_API_KEY"):
>   os.environ["COHERE_API_KEY"] = getpass.getpass("Enter API key for Cohere: ")
>
> from langchain_cohere import CohereEmbeddings
>
> embeddings = CohereEmbeddings(model="embed-english-v3.0")
```

> [accordion] Mistral AI
>
```bash
> pip install -qU langchain-mistralai
```
>
```python
> import getpass
> import os
>
> if not os.environ.get("MISTRALAI_API_KEY"):
>   os.environ["MISTRALAI_API_KEY"] = getpass.getpass("Enter API key for MistralAI: ")
>
> from langchain_mistralai import MistralAIEmbeddings
>
> embeddings = MistralAIEmbeddings(model="mistral-embed")
```

> [accordion] Nomic
>
```bash
> pip install -qU langchain-nomic
```
>
```python
> import getpass
> import os
>
> if not os.environ.get("NOMIC_API_KEY"):
>   os.environ["NOMIC_API_KEY"] = getpass.getpass("Enter API key for Nomic: ")
>
> from langchain_nomic import NomicEmbeddings
>
> embeddings = NomicEmbeddings(model="nomic-embed-text-v1.5")
```

> [accordion] NVIDIA
>
```bash
> pip install -qU langchain-nvidia-ai-endpoints
```
>
```python
> import getpass
> import os
>
> if not os.environ.get("NVIDIA_API_KEY"):
>   os.environ["NVIDIA_API_KEY"] = getpass.getpass("Enter API key for NVIDIA: ")
>
> from langchain_nvidia_ai_endpoints import NVIDIAEmbeddings
>
> embeddings = NVIDIAEmbeddings(model="NV-Embed-QA")
```

> [accordion] Voyage AI
>
```bash
> pip install -qU langchain-voyageai
```
>
```python
> import getpass
> import os
>
> if not os.environ.get("VOYAGE_API_KEY"):
>   os.environ["VOYAGE_API_KEY"] = getpass.getpass("Enter API key for Voyage AI: ")
>
> from langchain_voyageai import VoyageAIEmbeddings
>
> embeddings = VoyageAIEmbeddings(model="voyage-3")
```
>
> For more information, see the [Voyage AI documentation](https://www.mongodb.com/docs/voyageai/models/text-embeddings/).

> [accordion] IBM watsonx
>
```bash
> pip install -qU langchain-ibm
```
>
```python
> import getpass
> import os
>
> if not os.environ.get("WATSONX_APIKEY"):
>   os.environ["WATSONX_APIKEY"] = getpass.getpass("Enter API key for IBM watsonx: ")
>
> from langchain_ibm import WatsonxEmbeddings
>
> embeddings = WatsonxEmbeddings(
>     model_id="ibm/slate-125m-english-rtrvr",
>     url="https://us-south.ml.cloud.ibm.com",
>     project_id="<WATSONX PROJECT_ID>",
> )
```

> [accordion] Fake
>
```bash
> pip install -qU langchain-core
```
>
```python
> from langchain_core.embeddings import DeterministicFakeEmbedding
>
> embeddings = DeterministicFakeEmbedding(size=4096)
```

> [accordion] xAI
>
```bash
> pip install -qU langchain-xai
```
>
```python
> import getpass
> import os
>
> if not os.environ.get("XAI_API_KEY"):
>   os.environ["XAI_API_KEY"] = getpass.getpass("Enter API key for xAI: ")
>
> from langchain.chat_models import init_chat_model
>
> model = init_chat_model("grok-2", model_provider="xai")
```

> [accordion] Perplexity
>
```bash
> pip install -qU langchain-perplexity
```
>
```python
> import getpass
> import os
>
> if not os.environ.get("PPLX_API_KEY"):
>   os.environ["PPLX_API_KEY"] = getpass.getpass("Enter API key for Perplexity: ")
>
> from langchain.chat_models import init_chat_model
>
> model = init_chat_model("llama-3.1-sonar-small-128k-online", model_provider="perplexity")
```

> [accordion] DeepSeek
>
```bash
> pip install -qU langchain-deepseek
```
>
```python
> import getpass
> import os
>
> if not os.environ.get("DEEPSEEK_API_KEY"):
>   os.environ["DEEPSEEK_API_KEY"] = getpass.getpass("Enter API key for DeepSeek: ")
>
> from langchain.chat_models import init_chat_model
>
> model = init_chat_model("deepseek-chat", model_provider="deepseek")
```

**Select vector store:**

> [accordion] In-memory
>
**pip**

```bash
> pip install -qU langchain-core
```
>
**uv**

```bash
> uv add langchain-core
```
>
```python
> from langchain_core.vectorstores import InMemoryVectorStore
>
> vector_store = InMemoryVectorStore(embeddings)
```

> [accordion] Amazon OpenSearch
>
**pip**

```bash
> pip install -qU boto3
```
>
```python
> from opensearchpy import RequestsHttpConnection
>
> service = "es"  # must set the service as 'es'
> region = "us-east-2"
> credentials = boto3.Session(
>     aws_access_key_id="xxxxxx", aws_secret_access_key="xxxxx"
> ).get_credentials()
> awsauth = AWS4Auth("xxxxx", "xxxxxx", region, service, session_token=credentials.token)
>
> vector_store = OpenSearchVectorSearch.from_documents(
>     docs,
>     embeddings,
>     opensearch_url="host url",
>     http_auth=awsauth,
>     timeout=300,
>     use_ssl=True,
>     verify_certs=True,
>     connection_class=RequestsHttpConnection,
>     index_name="test-index",
> )
```

> [accordion] Amazon S3 Vectors
>
**pip**

```bash
> pip install -qU langchain-aws
```
>
**uv**

```bash
> uv add langchain-aws
```
>
```python
> from langchain_aws.vectorstores import AmazonS3Vectors
>
> vector_store = AmazonS3Vectors(
>     vector_bucket_name="my-vector-bucket",
>     index_name="my-index",
>     embedding=embeddings,
> )
```
>
> The S3 vector bucket must already exist. See the [Amazon S3 Vectors guide](vectorstores/s3_vectors.md) for details.

> [accordion] Astra DB
>
**pip**

```bash
> pip install -qU langchain-astradb
```
>
**uv**

```bash
> uv add langchain-astradb
```
>
```python
> from langchain_astradb import AstraDBVectorStore
>
> vector_store = AstraDBVectorStore(
>     embedding=embeddings,
>     api_endpoint=ASTRA_DB_API_ENDPOINT,
>     collection_name="astra_vector_langchain",
>     token=ASTRA_DB_APPLICATION_TOKEN,
>     namespace=ASTRA_DB_NAMESPACE,
> )
```

> [accordion] Azure Cosmos DB NoSQL
>
**pip**

```bash
> pip install -qU langchain-azure-cosmosdb azure-cosmos
```
>
**uv**

```bash
> uv add langchain-azure-cosmosdb azure-cosmos
```
>
```python
> from langchain_azure_cosmosdb import AzureCosmosDBNoSqlVectorSearch
>
> vector_search = AzureCosmosDBNoSqlVectorSearch.from_documents(
>     documents=docs,
>     embedding=openai_embeddings,
>     cosmos_client=cosmos_client,
>     database_name=database_name,
>     container_name=container_name,
>     vector_embedding_policy=vector_embedding_policy,
>     full_text_policy=full_text_policy,
>     indexing_policy=indexing_policy,
>     cosmos_container_properties=cosmos_container_properties,
>     cosmos_database_properties={},
>     full_text_search_enabled=True,
> )
```

> [accordion] Azure Cosmos DB Mongo vCore
>
**pip**

```bash
> pip install -qU langchain-azure-cosmosdb pymongo
```
>
**uv**

```bash
> uv add langchain-azure-cosmosdb pymongo
```
>
```python
> from langchain_azure_cosmosdb import AzureCosmosDBMongoVCoreVectorSearch
>
> vectorstore = AzureCosmosDBMongoVCoreVectorSearch.from_documents(
>     docs,
>     openai_embeddings,
>     collection=collection,
>     index_name=INDEX_NAME,
> )
```

> [accordion] Chroma
>
**pip**

```bash
> pip install -qU langchain-chroma
```
>
**uv**

```bash
> uv add langchain-chroma
```
>
```python
> from langchain_chroma import Chroma
>
> vector_store = Chroma(
>     collection_name="example_collection",
>     embedding_function=embeddings,
>     persist_directory="./chroma_langchain_db",  # Where to save data locally, remove if not necessary
> )
```

> [accordion] CockroachDB
>
**pip**

```bash
> pip install -qU langchain-cockroachdb
```
>
**uv**

```bash
> uv add langchain-cockroachdb
```
>
```python
> from langchain_cockroachdb import AsyncCockroachDBVectorStore, CockroachDBEngine
>
> CONNECTION_STRING = "cockroachdb://user:pass@host:26257/db?sslmode=verify-full"
>
> engine = CockroachDBEngine.from_connection_string(CONNECTION_STRING)
> await engine.ainit_vectorstore_table(
>     table_name="vectors",
>     vector_dimension=1536,
> )
>
> vector_store = AsyncCockroachDBVectorStore(
>     engine=engine,
>     embeddings=embeddings,
>     collection_name="vectors",
> )
```

> [accordion] Elasticsearch
>
> Install the package and start Elasticsearch locally using the [start-local](https://github.com/elastic/start-local) script:
>
```bash
> pip install -qU langchain-elasticsearch
> curl -fsSL https://elastic.co/start-local | sh
```
>
> This creates an `elastic-start-local` folder. To start Elasticsearch:
>
```bash
> cd elastic-start-local
> ./start.sh
```
>
> Elasticsearch will be available at `http://localhost:9200`. The password for the `elastic` user and API key are stored in the `.env` file in the `elastic-start-local` folder.
>
```python
> from langchain_elasticsearch import ElasticsearchStore
>
> vector_store = ElasticsearchStore(
>     index_name="langchain-demo",
>     embedding=embeddings,
>     es_url="http://localhost:9200",
> )
```

> [accordion] Google AlloyDB
>
**pip**

```bash
> pip install -qU langchain-google-alloydb-pg
```
>
**uv**

```bash
> uv add langchain-google-alloydb-pg
```
>
```python
> from langchain_google_alloydb_pg import AlloyDBEngine, AlloyDBVectorStore
>
> engine = AlloyDBEngine.from_instance(
>     project_id="my-project",
>     region="us-central1",
>     cluster="my-cluster",
>     instance="my-instance",
>     database="my-database",
> )
>
> vector_store = AlloyDBVectorStore.create_sync(
>     engine=engine,
>     table_name="my_vectors",
>     embedding_service=embeddings
> )
```

> [accordion] Milvus
>
**pip**

```bash
> pip install -qU langchain-milvus
```
>
**uv**

```bash
> uv add langchain-milvus
```
>
```python
> from langchain_milvus import Milvus
>
> URI = "./milvus_example.db"
>
> vector_store = Milvus(
>     embedding_function=embeddings,
>     connection_args={"uri": URI},
>     index_params={"index_type": "FLAT", "metric_type": "L2"},
> )
```

> [accordion] MongoDB
>
```bash
> pip install -qU langchain-mongodb
```
>
```python
> from langchain_mongodb import MongoDBAtlasVectorSearch
>
> vector_store = MongoDBAtlasVectorSearch(
>     embedding=embeddings,
>     collection=MONGODB_COLLECTION,
>     index_name=ATLAS_VECTOR_SEARCH_INDEX_NAME,
>     relevance_score_fn="cosine",
> )
```
>
> For more information, see the [MongoDB LangChain integration docs](https://www.mongodb.com/docs/atlas/ai-integrations/langchain/#vector-store).

> [accordion] PGVector
>
**pip**

```bash
> pip install -qU langchain-postgres
```
>
**uv**

```bash
> uv add langchain-postgres
```
>
```python
> from langchain_postgres import PGVector
>
> vector_store = PGVector(
>     embeddings=embeddings,
>     collection_name="my_docs",
>     connection="postgresql+psycopg://..."
> )
```

> [accordion] PGVectorStore
>
**pip**

```bash
> pip install -qU langchain-postgres
```
>
**uv**

```bash
> uv add langchain-postgres
```
>
```python
> from langchain_postgres import PGEngine, PGVectorStore
>
> pg_engine = PGEngine.from_connection_string(
>     url="postgresql+psycopg://..."
> )
>
> vector_store = PGVectorStore.create_sync(
>     engine=pg_engine,
>     table_name='test_table',
>     embedding_service=embedding
> )
```

> [accordion] Pinecone
>
**pip**

```bash
> pip install -qU langchain-pinecone
```
>
**uv**

```bash
> uv add langchain-pinecone
```
>
```python
> from langchain_pinecone import PineconeVectorStore
> from pinecone import Pinecone
>
> pc = Pinecone(api_key=...)
> index = pc.Index(index_name)
>
> vector_store = PineconeVectorStore(embedding=embeddings, index=index)
```

> [accordion] Qdrant
>
**pip**

```bash
> pip install -qU langchain-qdrant
```
>
**uv**

```bash
> uv add langchain-qdrant
```
>
```python
> from qdrant_client.models import Distance, VectorParams
> from langchain_qdrant import QdrantVectorStore
> from qdrant_client import QdrantClient
>
> client = QdrantClient(":memory:")
>
> vector_size = len(embeddings.embed_query("sample text"))
>
> if not client.collection_exists("test"):
>     client.create_collection(
>         collection_name="test",
>         vectors_config=VectorParams(size=vector_size, distance=Distance.COSINE)
>     )
> vector_store = QdrantVectorStore(
>     client=client,
>     collection_name="test",
>     embedding=embeddings,
> )
```

> [accordion] Redis
>
**pip**

```bash
> pip install -qU langchain-redis
```
>
**uv**

```bash
> uv add langchain-redis
```
>
```python
> import os
> from langchain_redis import RedisConfig, RedisVectorStore
>
> config = RedisConfig(
>     index_name="my_vectors",
>     redis_url=os.getenv("REDIS_URL", "redis://localhost:6379"),
>     distance_metric="COSINE"
> )
>
> vector_store = RedisVectorStore(embeddings=embeddings, config=config)
```

> [accordion] Oracle AI Database
>
**pip**

```bash
> pip install -qU langchain-oracledb
```
>
**uv**

```bash
> uv add langchain-oracledb
```
>
> > [!WARNING]
> >
> > The `langchain-community` package is no longer maintained. Examples that import from `langchain_community` may be outdated or broken. Use with caution.
>
```python
> import oracledb
> from langchain_oracledb.vectorstores import OracleVS
> from langchain_oracledb.vectorstores.oraclevs import create_index
> from langchain_community.vectorstores.utils import DistanceStrategy
>
> username = "<username>"
> password = "<password>"
> dsn = "<hostname>:<port>/<service_name>"
>
> connection = oracledb.connect(user=username, password=password, dsn=dsn)
>
> vector_store = OracleVS(
>     client=connection,
>     embedding_function=embedding_model,
>     table_name="VECTOR_SEARCH_DEMO",
>     distance_strategy=DistanceStrategy.EUCLIDEAN_DISTANCE
> )
```

> [accordion] turbopuffer
>
**pip**

```bash
> pip install -qU langchain-turbopuffer
```
>
**uv**

```bash
> uv add langchain-turbopuffer
```
>
```python
> from langchain_turbopuffer import TurbopufferVectorStore
> from turbopuffer import Turbopuffer
>
> tpuf = Turbopuffer(region="gcp-us-central1")
> ns = tpuf.namespace("langchain-test")
>
> vector_store = TurbopufferVectorStore(embedding=embeddings, namespace=ns)
```

> [accordion] Valkey
>
**pip**

```bash
> pip install -qU "langchain-aws[valkey]"
```
>
**uv**

```bash
> uv add langchain-aws --extra valkey
```
>
```python
> from langchain_aws.vectorstores import ValkeyVectorStore
>
> vector_store = ValkeyVectorStore(
>     embedding=embeddings,
>     valkey_url="valkey://localhost:6379",
>     index_name="my_index"
> )
```

> [accordion] Weaviate
>
**pip**

```bash
> pip install -qU langchain-weaviate
```
>
**uv**

```bash
> uv add langchain-weaviate
```
>
```python
> import weaviate
> from langchain_weaviate import WeaviateVectorStore
>
> # Assumes a local Weaviate instance on http://localhost:8080 with gRPC on 50051.
> # See the Weaviate guide for other deployment options (Weaviate Cloud, Docker, etc.).
> weaviate_client = weaviate.connect_to_local()
>
> vector_store = WeaviateVectorStore(
>     client=weaviate_client,
>     index_name="langchain_example",
>     text_key="text",
>     embedding=embeddings,
> )
```

| Vectorstore | Delete by ID | Filtering | Search by Vector | Search with score | Async | Passes Standard Tests | Multi Tenancy | IDs in add Documents | Downloads |
| :- | :- | :- | :- | :- | :- | :- | :- | :- | :- |
| [`ValkeyVectorStore`](vectorstores/valkey.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-aws/month)](https://pypi.org/project/langchain-aws/) |
| [`MongoDBAtlasVectorSearch`](vectorstores/mongodb_atlas.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-mongodb/month)](https://pypi.org/project/langchain-mongodb/) |
| [`QdrantVectorStore`](vectorstores/qdrant.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-qdrant/month)](https://pypi.org/project/langchain-qdrant/) |
| [`PineconeVectorStore`](vectorstores/pinecone.md) | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-pinecone/month)](https://pypi.org/project/langchain-pinecone/) |
| [`DatabricksVectorSearch`](vectorstores/databricks_vector_search.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/databricks-langchain/month)](https://pypi.org/project/databricks-langchain/) |
| [`Weaviate`](vectorstores/weaviate.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-weaviate/month)](https://pypi.org/project/langchain-weaviate/) |
| [`Milvus`](vectorstores/milvus.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-milvus/month)](https://pypi.org/project/langchain-milvus/) |
| [`AstraDBVectorStore`](vectorstores/astradb.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-astradb/month)](https://pypi.org/project/langchain-astradb/) |
| [`Oracle AI Database`](vectorstores/oracle.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-oracledb/month)](https://pypi.org/project/langchain-oracledb/) |
| [`ElasticsearchStore`](vectorstores/elasticsearch.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-elasticsearch/month)](https://pypi.org/project/langchain-elasticsearch/) |
| [`RedisVectorStore`](vectorstores/redis.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-redis/month)](https://pypi.org/project/langchain-redis/) |
| [`Google AlloyDB`](vectorstores/google_alloydb.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-google-alloydb-pg/month)](https://pypi.org/project/langchain-google-alloydb-pg/) |
| [`AzureCosmosDBMongoVCoreVectorStore`](vectorstores/azure_cosmos_db_mongo_vcore.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-azure-cosmosdb/month)](https://pypi.org/project/langchain-azure-cosmosdb/) |
| [`AzureCosmosDBNoSqlVectorStore`](vectorstores/azure_cosmos_db_no_sql.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-azure-cosmosdb/month)](https://pypi.org/project/langchain-azure-cosmosdb/) |
| [`InMemoryVectorStore`](vectorstores/in_memory.md) | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | N/A |

## All vector stores

| Vectorstore | Delete by ID | Filtering | Search by Vector | Search with score | Async | Passes Standard Tests | Multi Tenancy | IDs in add Documents | Downloads |
| :- | :- | :- | :- | :- | :- | :- | :- | :- | :- |
| [`Feature Store on Gemini Enterprise Agent Platform`](vectorstores/google_vertex_ai_feature_store.md) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-google-vertexai/month)](https://pypi.org/project/langchain-google-vertexai/) |
| [`Google bigquery vector search`](vectorstores/google_bigquery_vector_search.md) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-google-vertexai/month)](https://pypi.org/project/langchain-google-vertexai/) |
| [`Vector Search on Gemini Enterprise Agent Platform`](vectorstores/google_vertex_ai_vector_search.md) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-google-vertexai/month)](https://pypi.org/project/langchain-google-vertexai/) |
| [`Amazon MemoryDB`](vectorstores/memorydb.md) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-aws/month)](https://pypi.org/project/langchain-aws/) |
| [`AmazonS3Vectors`](vectorstores/s3_vectors.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-aws/month)](https://pypi.org/project/langchain-aws/) |
| [`ValkeyVectorStore`](vectorstores/valkey.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-aws/month)](https://pypi.org/project/langchain-aws/) |
| [`PGVector`](vectorstores/pgvector.md) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-postgres/month)](https://pypi.org/project/langchain-postgres/) |
| [`PGVectorStore`](vectorstores/pgvectorstore.md) | ✅ | ✅ | ✅ | ✅ | ✅ | | | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-postgres/month)](https://pypi.org/project/langchain-postgres/) |
| [`MongoDBAtlasVectorSearch`](vectorstores/mongodb_atlas.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-mongodb/month)](https://pypi.org/project/langchain-mongodb/) |
| [`QdrantVectorStore`](vectorstores/qdrant.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-qdrant/month)](https://pypi.org/project/langchain-qdrant/) |
| [`Chroma`](vectorstores/chroma.md) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-chroma/month)](https://pypi.org/project/langchain-chroma/) |
| [`AzureSearch`](vectorstores/azuresearch.md) | ✅ | ✅ | | ✅ | ✅ | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-azure-ai/month)](https://pypi.org/project/langchain-azure-ai/) |
| [`Pinecone (Sparse)`](vectorstores/pinecone_sparse.md) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-pinecone/month)](https://pypi.org/project/langchain-pinecone/) |
| [`PineconeVectorStore`](vectorstores/pinecone.md) | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-pinecone/month)](https://pypi.org/project/langchain-pinecone/) |
| [`DatabricksVectorSearch`](vectorstores/databricks_vector_search.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/databricks-langchain/month)](https://pypi.org/project/databricks-langchain/) |
| [`Weaviate`](vectorstores/weaviate.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-weaviate/month)](https://pypi.org/project/langchain-weaviate/) |
| [`Neo4j vector index`](vectorstores/neo4jvector.md) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-neo4j/month)](https://pypi.org/project/langchain-neo4j/) |
| [`Milvus`](vectorstores/milvus.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-milvus/month)](https://pypi.org/project/langchain-milvus/) |
| [`AstraDBVectorStore`](vectorstores/astradb.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-astradb/month)](https://pypi.org/project/langchain-astradb/) |
| [`Oracle AI Database`](vectorstores/oracle.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-oracledb/month)](https://pypi.org/project/langchain-oracledb/) |
| [`ElasticsearchStore`](vectorstores/elasticsearch.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-elasticsearch/month)](https://pypi.org/project/langchain-elasticsearch/) |
| [`RedisVectorStore`](vectorstores/redis.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-redis/month)](https://pypi.org/project/langchain-redis/) |
| [`Google AlloyDB`](vectorstores/google_alloydb.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-google-alloydb-pg/month)](https://pypi.org/project/langchain-google-alloydb-pg/) |
| [`Google cloud SQL for postgresql`](vectorstores/google_cloud_sql_pg.md) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-google-cloud-sql-pg/month)](https://pypi.org/project/langchain-google-cloud-sql-pg/) |
| [`AzureCosmosDBMongoVCoreVectorStore`](vectorstores/azure_cosmos_db_mongo_vcore.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-azure-cosmosdb/month)](https://pypi.org/project/langchain-azure-cosmosdb/) |
| [`AzureCosmosDBNoSqlVectorStore`](vectorstores/azure_cosmos_db_no_sql.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-azure-cosmosdb/month)](https://pypi.org/project/langchain-azure-cosmosdb/) |
| [`Google firestore`](vectorstores/google_firestore.md) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-google-firestore/month)](https://pypi.org/project/langchain-google-firestore/) |
| [`SemanticaVectorStore`](https://docs.getsemantica.ai/integrations/langchain) | ❌ | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/semantica/month)](https://pypi.org/project/semantica/) |
| [`Sap hana cloud vector engine`](vectorstores/sap_hanavector.md) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-hana/month)](https://pypi.org/project/langchain-hana/) |
| [`DuckDBVectorsStore`](https://bernard357.github.io/duckdb-vectors/langchain-guide) | ✅ | ✅ | ❌ | ✅ | | | | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/duckdb-vectors/month)](https://pypi.org/project/duckdb-vectors/) |
| [`Google spanner`](vectorstores/google_spanner.md) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-google-spanner/month)](https://pypi.org/project/langchain-google-spanner/) |
| [`CockroachDBVectorStore`](https://cockroachdb.github.io/langchain-cockroachdb/guides/vector-store/) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-cockroachdb/month)](https://pypi.org/project/langchain-cockroachdb/) |
| [`IBM db2 vector store and vector search`](https://github.com/langchain-ai/langchain-ibm/tree/main/libs/langchain-db2) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-db2/month)](https://pypi.org/project/langchain-db2/) |
| [`Azure database for postgresql - flexible server`](vectorstores/azure_db_for_postgresql.md) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-azure-postgresql/month)](https://pypi.org/project/langchain-azure-postgresql/) |
| [`CouchbaseSearchVectorStore`](https://docs.couchbase.com/server/current/vector-search/vector-search.html) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-couchbase/month)](https://pypi.org/project/langchain-couchbase/) |
| [`InfinoVectorStore`](https://infino.ai/docs) | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-infino/month)](https://pypi.org/project/langchain-infino/) |
| [`MixpeekVectorStore`](https://mixpeek.com/docs/agent-integrations/langchain) | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-mixpeek/month)](https://pypi.org/project/langchain-mixpeek/) |
| [`OceanbaseVectorStore`](https://pypi.org/project/langchain-oceanbase/) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-oceanbase/month)](https://pypi.org/project/langchain-oceanbase/) |
| [`OpensolrVectorStore`](https://opensolr.com/langchain) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-opensolr/month)](https://pypi.org/project/langchain-opensolr/) |
| [`SingleStoreVectorStore`](https://docs.singlestore.com/cloud/developer-resources/functional-extensions/working-with-vector-data/) | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-singlestore/month)](https://pypi.org/project/langchain-singlestore/) |
| [`SQLServer`](https://learn.microsoft.com/en-us/azure/azure-sql/database/ai-artificial-intelligence-intelligent-applications?view=azuresql) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-sqlserver/month)](https://pypi.org/project/langchain-sqlserver/) |
| [`YDB`](https://ydb.tech/) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-ydb/month)](https://pypi.org/project/langchain-ydb/) |
| [`SQLiteKcivec`](https://github.com/KimYuki3/kci-vec-src/tree/main/integrations/sqlite#langchain) | ✅ | ✅ | ✅ | ✅ | | ✅ | ❌ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/sqlite-kcivec/month)](https://pypi.org/project/sqlite-kcivec/) |
| [`BigtableVectorStore`](https://cloud.google.com/bigtable) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-google-bigtable/month)](https://pypi.org/project/langchain-google-bigtable/) |
| [`Intel's visual data management system (VDMS)`](https://github.com/IntelLabs/vdms) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-vdms/month)](https://pypi.org/project/langchain-vdms/) |
| [`Mariadb`](https://mariadb.com/docs/connectors/other/langchain-mariadb/api-reference) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-mariadb/month)](https://pypi.org/project/langchain-mariadb/) |
| [`PiyAPIVectorStore`](https://docs.negentro.tech/integrations/langchain) | ✅ | | ❌ | ✅ | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/piyapi-langchain/month)](https://pypi.org/project/piyapi-langchain/) |
| [`TeradataVectorStore`](https://github.com/Teradata/langchain-teradata) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-teradata/month)](https://pypi.org/project/langchain-teradata/) |
| [`ZeusDB`](https://docs.zeusdb.com/en/latest/) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-zeusdb/month)](https://pypi.org/project/langchain-zeusdb/) |
| [`SereneDB`](https://serenedb.com/docs/clients/langchain-serenedb) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-serenedb/month)](https://pypi.org/project/langchain-serenedb/) |
| [`Google cloud SQL for mysql`](vectorstores/google_cloud_sql_mysql.md) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-google-cloud-sql-mysql/month)](https://pypi.org/project/langchain-google-cloud-sql-mysql/) |
| [`PolarDBXVectorStore`](https://github.com/polardb/langchain-polardbx) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-polardbx/month)](https://pypi.org/project/langchain-polardbx/) |
| [`ShannonBaseVectorStore`](https://github.com/apoorva-01/langchain-shannonbase) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-shannonbase/month)](https://pypi.org/project/langchain-shannonbase/) |
| [`SurrealDBVectorStore`](https://surrealdb.com/docs/build/deployment/surrealdb-cloud/getting-started) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-surrealdb/month)](https://pypi.org/project/langchain-surrealdb/) |
| [`openGauss`](https://github.com/mpb159753/langchain-opengauss) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-opengauss/month)](https://pypi.org/project/langchain-opengauss/) |
| [`CyborgDB`](https://docs.cyborg.co/versions/latest/integrations/langchain/introduction) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-cyborgdb/month)](https://pypi.org/project/langchain-cyborgdb/) |
| [`FalkorDBVector`](https://docs.falkordb.com/genai-tools/langchain.html) | | ✅ | ✅ | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-falkordb/month)](https://pypi.org/project/langchain-falkordb/) |
| [`Activeloop Deep lake`](https://docs.deeplake.ai/) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-deeplake/month)](https://pypi.org/project/langchain-deeplake/) |
| [`LambdaDB`](https://docs.lambdadb.ai/guides/get-started/quickstart) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-lambdadb/month)](https://pypi.org/project/langchain-lambdadb/) |
| [`turbopuffer`](vectorstores/turbopuffer.md) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-turbopuffer/month)](https://pypi.org/project/langchain-turbopuffer/) |
| [`HouyiVectorStore`](https://github.com/houyidb-community/houyidb/blob/main/sdk/python/langchain-houyidb/README.en.md) | ✅ | ✅ | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-houyidb/month)](https://pypi.org/project/langchain-houyidb/) |
| [`AMUVectorStore`](https://github.com/sangaraju1988/amu-pgvector#readme) | ✅ | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-amu/month)](https://pypi.org/project/langchain-amu/) |
| [`Kinetica vectorstore`](https://github.com/kineticadb/langchain-kinetica) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-kinetica/month)](https://pypi.org/project/langchain-kinetica/) |
| [`Vectara`](https://docs.vectara.com/) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-vectara/month)](https://pypi.org/project/langchain-vectara/) |
| [`Google memorystore for Redis`](vectorstores/google_memorystore_redis.md) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-google-memorystore-redis/month)](https://pypi.org/project/langchain-google-memorystore-redis/) |
| [`VastDBVectorStore`](https://github.com/vast-data/vast-vector-store) | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-vastdb/month)](https://pypi.org/project/langchain-vastdb/) |
| [`Moorcheh`](https://github.com/moorcheh-ai/langchain-moorcheh) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-moorcheh/month)](https://pypi.org/project/langchain-moorcheh/) |
| [`Gel`](https://github.com/geldata/langchain-gel) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-gel/month)](https://pypi.org/project/langchain-gel/) |
| [`PixeltableVectorStore`](https://docs.pixeltable.com/overview/pixeltable) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-pixeltable/month)](https://pypi.org/project/langchain-pixeltable/) |
| [`Firebolt`](https://docs.firebolt.io/guides/integrations/langchain) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-firebolt/month)](https://pypi.org/project/langchain-firebolt/) |
| [`Vedb for mysql`](https://docs.volcengine.com/docs/6357?lang=en) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-volcengine-mysql/month)](https://pypi.org/project/langchain-volcengine-mysql/) |
| [`Volcengine rds for mysql`](https://docs.volcengine.com/docs/6313?lang=en) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-volcengine-mysql/month)](https://pypi.org/project/langchain-volcengine-mysql/) |
| [`TypesenseVectorStore`](https://github.com/typesense/langchain-typesense#readme) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-typesense/month)](https://pypi.org/project/langchain-typesense/) |
| [`SynapCoresVectorStore`](https://github.com/SynapCores/langchain-synapcores#readme) | | ✅ | | ✅ | | | | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-synapcores/month)](https://pypi.org/project/langchain-synapcores/) |
| [`Actian VectorAI DB`](https://docs.vectoraidb.actian.com) | ✅ | ✅ | ✅ | ✅ | ✅ | | | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-actian-vectorai/month)](https://pypi.org/project/langchain-actian-vectorai/) |
| [`PolarDBPGVector`](https://github.com/polardb/langchain-polardb-pg) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-polardb-pg/month)](https://pypi.org/project/langchain-polardb-pg/) |
| [`VectorPandaStore`](https://www.vectorpanda.com/docs/tutorials/langchain) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-vectorpanda/month)](https://pypi.org/project/langchain-vectorpanda/) |
| [`DeweyVectorStore`](https://github.com/meetdewey/langchain-dewey) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-dewey/month)](https://pypi.org/project/langchain-dewey/) |
| [`RushDBVectorStore`](https://docs.rushdb.com/connect/langchain) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-rushdb/month)](https://pypi.org/project/langchain-rushdb/) |
| [`DXMTVectorDB`](https://github.com/dxmt/dxmt/tree/main/vectordb/clients/langchain-dxmt) | ✅ | ✅ | ✅ | ✅ | ✅ | | | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-dxmt/month)](https://pypi.org/project/langchain-dxmt/) |
| [`InfinispanVectorStore`](https://github.com/infinispan/langchain-infinispan/blob/main/libs/infinispan/README.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-infinispan/month)](https://pypi.org/project/langchain-infinispan/) |
| [`ChDBVectorStore`](https://github.com/chdb-io/langchain-chdb) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-chdb/month)](https://pypi.org/project/langchain-chdb/) |
| [`Alibaba cloud mysql`](https://github.com/wangkuahai/langchain-alibabacloud-mysql) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-alibabacloud-mysql/month)](https://pypi.org/project/langchain-alibabacloud-mysql/) |
| [`RostamVectorStore`](https://github.com/rostamlabs/rostam/tree/main/clients/langchain-rostam) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-rostam/month)](https://pypi.org/project/langchain-rostam/) |
| [`YantrikDBVectorStore`](https://github.com/yantrikos/langchain-yantrikdb#readme) | ✅ | | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-yantrikdb/month)](https://pypi.org/project/langchain-yantrikdb/) |
| [`PolignVectorStore`](https://github.com/Polign/polign/tree/main/python/langchain-polign) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-polign/month)](https://pypi.org/project/langchain-polign/) |
| [`LindormVectorStore`](https://help.aliyun.com/en/lindorm/user-guide/enable-vector-engine) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/langchain-lindorm-integration/month)](https://pypi.org/project/langchain-lindorm-integration/) |
| [`ChronoVecVectorStore`](https://mchl-labs.github.io/chronovec/integrations/langchain) | | | | | | | | | [  ![Downloads per month](https://static.pepy.tech/badge/chronovec/month)](https://pypi.org/project/chronovec/) |
| [`WarmVectorStore`](https://github.com/writerslogic/warm/blob/main/integrations/python/README.md) | ✅ | ✅ | ✅ | ✅ | ✅ | | | | [  ![Downloads per month](https://static.pepy.tech/badge/warm-integrations/month)](https://pypi.org/project/warm-integrations/) |
| [`FAISS`](https://github.com/facebookresearch/faiss) | | | | | | | | | N/A |
| [`InMemoryVectorStore`](vectorstores/in_memory.md) | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | N/A |

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/vectorstores/index.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
