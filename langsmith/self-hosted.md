---
title: "Self-hosted LangSmith"
description: "Run LangSmith in your own Kubernetes cluster. Compare default features such as Insights and Engine chat with optional features such as Sandboxes and Fleet."
source: "https://docs.langchain.com/langsmith/self-hosted"
category: "docs"
tags: [docs, langsmith, self-hosted]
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

# Self-hosted LangSmith

> Run LangSmith in your own Kubernetes cluster. Compare default features such as Insights and Engine chat with optional features such as Sandboxes and Fleet.

> [!NOTE]
>
> Self-hosted LangSmith is an add-on to the Enterprise plan designed for LangChain's largest, most security-conscious customers. For more details, refer to [Pricing](https://www.langchain.com/pricing). [Contact our sales team](https://www.langchain.com/contact-sales) if you want a license key to trial LangSmith in your environment.

Self-hosted LangSmith runs the LangSmith platform in your own infrastructure so that trace and operational data stay in your environment. For what LangChain provides and what you own, see the [self-hosted shared responsibility model](self-hosted-shared-responsibility.md). The base installation includes [observability](observability.md), [evaluation](evaluation.md), [prompt engineering](prompt-context-hub.md#prompts), [Insights](insights.md), and [Engine chat](ask-engine.md). You can add [Sandboxes](sandboxes.md), [Engine recommendations and fixes](engine.md), [Fleet](fleet/index.md), [LLM Gateway](llm-gateway.md), and [Agent Server hosting](deploy-to-self-hosted-overview.md) when your use case requires them.

## Features

| Feature | Availability | What setup requires |
| - | - | - |
| Observability, evaluation, and prompt engineering | Included | The [base installation](kubernetes.md). |
| [Insights](insights.md) and [Engine chat](ask-engine.md) (formerly LangSmith Chat and Polly) | Enabled by default in Helm chart version 0.15.1 or later | One encryption key per feature and model access. See [Configure Insights and Engine chat](self-host-insights-chat.md). |
| [Sandboxes](enable-self-hosted-sandboxes.md) | Optional | KVM-capable nodes and JuiceFS storage on EKS, GKE, or AKS. |
| [Engine recommendations and fixes](engine-self-hosted.md) | Optional | Sandboxes, a license with the Engine entitlement, and Helm chart version 0.16.0 or later. Air-gapped installations require Helm chart version 0.17.0 or later. |
| [Fleet](enable-self-hosted-fleet.md) | Optional | Fleet services in your cluster. Does not require Agent Server hosting. |
| [LLM Gateway](llm-gateway-self-hosted.md) | Optional (beta) | Helm chart version 0.17.1 or later. The `agent-gateway` service needs access to PostgreSQL, Redis, and other LangSmith pods. |
| [Agent Server hosting](enable-self-hosted-agent-server.md) | Optional | KEDA, an ingress, and a control plane and data plane. To run Agent Servers without a control plane, see [standalone servers](deploy-standalone-server.md). |
| [LangSmith Managed Agents](python/managed-agents-deploy.md#select-a-self-hosted-instance) | Optional in LangSmith v0.18 or later | Agent Server hosting and a container registry for agent images. Connections, sandboxes, schedules, and Slack apps also need their services enabled. Use LangSmith Managed Agents CLI and SDK v0.11 or later. |

## Architecture

A self-hosted LangSmith instance runs a set of application services backed by several storage services. When you enable [SmithDB](self-host-smithdb.md), its services run inside the application, and its metastore and object storage join the storage services.

![Self-hosted LangSmith architecture showing the application services, including SmithDB, and the storage services inside your network](https://mintcdn.com/langchain-5e9cc07a/_f6szyy0yLkfc_tI/langsmith/images/self-hosted-architecture-light.png?fit=max\&auto=format\&n=_f6szyy0yLkfc_tI\&q=85\&s=08fe7e7229ce4633b99c7d59f8448013)

The diagram groups the backend, platform backend, queue, ingest queue, and Insights and Engine chat agents as backend services. The [Services](#services) table describes each one.

To access the LangSmith UI and send API requests, expose the [LangSmith frontend](#services) service. Depending on your installation method, this can be a load balancer or a port exposed on the host machine.

For architecture patterns and best practices on each cloud provider, see the [AWS](aws-self-hosted.md), [GCP](gcp-self-hosted.md), and [Azure](azure-self-hosted.md) guides.

### Services

| Service | Description |
| - | - |
|  **LangSmith frontend** | The frontend uses Nginx to serve the LangSmith UI and route API requests to the other servers. This serves as the entrypoint for the application and is the only component that must be exposed to users. |
|  **LangSmith backend** | The backend is the main entrypoint for CRUD API requests and handles the majority of the business logic for the application. This includes handling requests from the frontend and SDK, preparing traces for ingestion, and supporting the hub API. |
|  **LangSmith queue** | The queue handles incoming traces and feedback to ensure that they are ingested and persisted into the traces and feedback datastore asynchronously, handling checks for data integrity and ensuring successful insert into the datastore, handling retries in situations such as database errors or the temporary inability to connect to the database. |
|  **LangSmith ingest queue** | The ingest queue is a worker that persists queued runs and feedback into the traces and feedback datastore. It also runs background tasks, such as backfills. |
|  **LangSmith platform backend** | The platform backend is another critical service that primarily handles authentication, run ingestion, and other high-volume tasks. |
|  **LangSmith Playground** | The Playground is a service that handles forwarding requests to various LLM APIs to support the Playground feature. This can also be used to connect to your own custom model servers. |
|  **LangSmith ACE (Arbitrary Code Execution) backend** | The ACE backend is a service that handles executing arbitrary code in a secure environment. This is used to support running custom code within LangSmith. |
|  **Insights and Engine chat agents** | The [Insights](insights.md) and [Engine chat](ask-engine.md) agents run as separate deployments, each with its own bundled PostgreSQL and Redis. Both are enabled by default. See [Configure Insights and Engine chat](self-host-insights-chat.md). |

### Storage services

> [!NOTE]
>
> LangSmith bundles all storage services by default. You can configure it to use external versions of all storage services. For production, use external storage services.

| Service | Description |
| - | - |
|  **ClickHouse** | [ClickHouse](https://clickhouse.com/docs/en/intro) is a high-performance, column-oriented SQL database management system (DBMS) for online analytical processing (OLAP). LangSmith uses ClickHouse as the primary data store for traces and feedback (high-volume data). On LangSmith 0.17 and later, a new installation can run [SmithDB](self-host-smithdb.md) without ClickHouse. 💡 [Connect to external ClickHouse](self-host-external-clickhouse.md) |
|  **SmithDB** | SmithDB is an optional columnar datastore built for agent trace data: deeply nested spans, multi-modal content, and spans that stay open for hours. SmithDB is available on LangSmith 0.17 and later. It requires a dedicated PostgreSQL 18 or later database for its metastore and a dedicated object storage bucket, separate from the main PostgreSQL database and blob storage. 💡 [Enable SmithDB](self-host-smithdb.md) - [Prepare supporting infrastructure](self-host-smithdb-infrastructure.md) |
|  **PostgreSQL** | [PostgreSQL](https://www.postgresql.org/about/) is a powerful, open source object-relational database system that uses and extends the SQL language combined with many features that safely store and scale the most complicated data workloads. LangSmith uses PostgreSQL as the primary data store for transactional workloads and operational data (almost everything besides traces and feedback). 💡 [Connect to external PostgreSQL](self-host-external-postgres.md) - AWS RDS, GCP Cloud SQL, Azure Database |
|  **Redis / Valkey** | [Redis](https://github.com/redis/redis) is a powerful in-memory key-value database that persists on disk. By holding data in memory, Redis offers high performance for operations like caching. LangSmith uses Redis to back queuing and caching operations. [Valkey](https://valkey.io/) is also officially supported as a drop-in replacement for Redis. 💡 [Connect to external Redis or Valkey](self-host-external-redis.md) - AWS ElastiCache, GCP Memorystore, Azure Cache |
|  **Blob storage** | LangSmith supports several blob storage providers, including [AWS S3](https://aws.amazon.com/s3/), [Azure Blob Storage](https://azure.microsoft.com/en-us/services/storage/blobs/), and [Google Cloud Storage](https://cloud.google.com/storage). LangSmith uses blob storage to store large files, such as trace artifacts, feedback attachments, and other large data objects. Blob storage is required as of LangSmith v0.18. When you do not configure your own, the Helm chart deploys RustFS in your cluster. For production, use external blob storage. 💡 [Configure blob storage](self-host-blob-storage.md) - AWS S3, GCP GCS, Azure Blob |

## Installation procedures

This page is an overview. The installation itself happens in the [Kubernetes installation guide](kubernetes.md), and optional features have their own setup guides.

To go from this page to a running instance:

**1. Install the base platform**

Follow [Self-host LangSmith on Kubernetes](kubernetes.md) from start to finish. It covers prerequisites, Helm configuration, Insights and Engine chat encryption keys, deployment, and verification. When you complete it, you have a running LangSmith instance with observability, evaluation, prompt engineering, Insights, and Engine chat.

Before you start, review the [minimum versions for self-hosting dependencies](self-host-dependency-versions.md). To provision the cluster, datastores, and Helm release together, use [Deploy with Terraform](self-host-terraform.md) instead of the Helm-only guide.

To install through a guided console instead of editing Helm values yourself, use [Mission Control](self-hosted-mission-control.md#install-langsmith-with-the-guided-install). Its guided install has its own version and storage requirements, so check them before you start.

**2. (Optional) Add features**

After the base platform is running, enable the optional features your use case requires from the [Features](#features) table. See [Configure additional self-hosted features](self-host-additional-features.md). Skip this step if the base installation covers your use case.

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/self-hosted.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
