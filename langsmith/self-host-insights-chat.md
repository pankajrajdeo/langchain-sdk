---
title: "Configure Insights and Engine chat on self-hosted LangSmith"
description: "Configure encryption keys and model access for Insights and Engine chat on self-hosted LangSmith, disable either feature, or upgrade a legacy configuration."
source: "https://docs.langchain.com/langsmith/self-host-insights-chat"
category: "docs"
tags: [docs, langsmith, self-host-insights-chat]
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

# Configure Insights and Engine chat on self-hosted LangSmith

> Configure encryption keys and model access for Insights and Engine chat on self-hosted LangSmith, disable either feature, or upgrade a legacy configuration.

[Insights](insights.md) analyzes traces. To [ask Engine questions about your LangSmith data](ask-engine.md), select **Chat**. Earlier versions called this feature LangSmith Chat or Polly.

Helm chart version 0.15.1 or later enables Insights and Engine chat by default as part of the base installation. They do not require any [additional features](self-host-additional-features.md), such as Sandboxes, Fleet, or Agent Server hosting.

> [!NOTE]
>
> For charts before 0.15.1, Insights and Engine chat are not enabled by default. Use the configuration supported by your pinned chart, or upgrade before following this guide.

Each feature requires its own Fernet encryption key and model access. If you followed the [Kubernetes installation guide](kubernetes.md), you already set the keys in `langsmith_config.yaml`. Continue with [Configure model access](#configure-model-access).

## Check whether Insights runs continuously

How Insights analyzes traces depends on your LangSmith version and datastore:

* **v0.18 or later, with SmithDB queries and ingestion enabled for every workspace**: [Continuous Insights](insights.md) categorizes new traces as they arrive. It turns on automatically once LangSmith [queries SmithDB](self-host-smithdb-install.md#step-6-switch-queries-to-smithdb) and finishes a one-time migration of existing batch reports. No configuration is needed.
* **Otherwise**: Insights generates [batch reports](insights-batch-reports.md) over a sample of traces, once or on a schedule.

ClickHouse support ends in LangSmith v0.19. For what else SmithDB enables, see [SmithDB feature availability](self-host-smithdb-features.md).

## Set the encryption keys

To generate one key per feature, see [Keys and secrets](kubernetes.md#keys-and-secrets). Do not commit encryption keys to version control.

Provide the keys in one of two ways:

* **Inline**: Set `insights.encryptionKey` and `polly.encryptionKey` in `langsmith_config.yaml`, as in the [minimum configuration](kubernetes.md#configure-your-helm-charts).
* **Existing Secret**: Add `insights_encryption_key` and `polly_encryption_key` to your [existing LangSmith app Secret](self-host-using-an-existing-secret.md#parameters). Reference it through `config.existingSecretName`.

Apply your Helm configuration:

```bash
helm upgrade -i langsmith langchain/langsmith --values langsmith_config.yaml --version <version> -n <namespace> --wait --debug
```

## Configure model access

Insights and Engine chat call models through your own [provider credentials and model configurations](model-configurations.md) rather than LangSmith Cloud LSUs. For keyless Vertex AI on GKE, see [Configure GKE workload identity](self-host-gke-vertex-ai-workload-identity.md).

## Disable Insights or Engine chat

Disable either feature when your installation does not need it. Set the corresponding top-level flag to `false` in your [`langsmith_config.yaml`](kubernetes.md#configure-your-helm-charts). You do not need an encryption key for a disabled feature.

```yaml
insights:
  enabled: false

polly:
  enabled: false
```

Apply your Helm configuration:

```bash
helm upgrade -i langsmith langchain/langsmith --values langsmith_config.yaml --version <version> -n <namespace> --wait --debug
```

Disabling Insights does not disable Engine or remove their shared deployment when `engine.enabled` is `true`.

## Upgrade existing configurations

This section applies only to installations upgrading from earlier chart versions.

Current charts reject the legacy `config.insights`, `config.polly`, and `backend.agentBootstrap` settings. Remove these settings rather than setting them to `false`. Contact technical support through the [Support Portal](https://support.langchain.com) for legacy deployment migration guidance.

Starting with chart 0.16.0, Insights and Engine share the `langsmith-insights-engine` image and deployment. This does not enable Engine. Move legacy `insights.apiServer`, `insights.queue`, `insights.postgres`, `insights.redis`, and `insights.namePrefix` values to `engineInsightsAgent`. Keep `insights.enabled` and `insights.encryptionKey` under `insights`.

If you pin the retired `langsmith-clio` image, remove or update that pin before upgrading. For private registries, mirror `langsmith-insights-engine`. See [Mirroring images](self-host-mirroring-images.md#additional-images-for-engine).

For the general upgrade procedure, see [Upgrade an installation](self-host-upgrades.md).

## See also

* [Self-host LangSmith on Kubernetes](kubernetes.md)
* [Configure model access](model-configurations.md)
* [Configure additional self-hosted features](self-host-additional-features.md)

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/self-host-insights-chat.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
