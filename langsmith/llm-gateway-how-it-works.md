---
title: "How the LLM Gateway works"
description: "Understand what the LLM Gateway does to each request, how upstream credentials are resolved, and where the gateway is available."
source: "https://docs.langchain.com/langsmith/llm-gateway-how-it-works"
category: "docs"
tags: [docs, langsmith, llm-gateway-how-it-works]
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

# How the LLM Gateway works

> Understand what the LLM Gateway does to each request, how upstream credentials are resolved, and where the gateway is available.

> [!NOTE]
>
> The LLM Gateway is in [beta](release-stages.md).

The LLM Gateway sits between your application and the model providers your workspace has configured. It authenticates the caller, selects an upstream route, applies governance policies, translates between API formats, and traces the result.

## Follow a request through the gateway

The gateway performs these steps for each request to the standard endpoint. The provider keys, permissions, and policies it applies come from [setting up the gateway](llm-gateway-admin-setup.md).

1. **Authenticate and authorize the caller** from the LangSmith API key, including the `gateway:invoke` permission check. For details, see [Authenticate to the LLM Gateway](llm-gateway-authentication.md).
2. **Resolve the route** from the endpoint and the model ID, including any configured [model route](llm-gateway-fallbacks.md).
3. **Load the upstream credential**, such as a workspace provider key or a [Gateway Credits](llm-gateway-credits.md) credential. For details, see [Provider authentication](llm-gateway-provider-authentication.md).
4. **Evaluate pre-request policies.** [Spend](llm-gateway-spend-policies.md), [rate](llm-gateway-rate-limit-policies.md), and [model access](llm-gateway-model-access-policies.md) limits can block the request. [Data protection policies](llm-gateway-data-policy.md) run against the request body and redact it when configured.
5. **Translate the request** when the selected provider uses a different API format. For details, see [Understand translation behavior](llm-gateway-api-formats.md#understand-translation-behavior).
6. **Send the request upstream** and receive or stream the provider response.
7. **Translate the response** back into the API format the client requested, and restore redaction placeholders where applicable.
8. **Return the response** to the caller, recording usage, cost, routing and policy metadata, and the LangSmith trace. For details, see [View LLM Gateway traces](llm-gateway-traces.md).

[Direct model access](llm-gateway-direct-model-access.md) skips steps 5 and 7. The gateway still authenticates, resolves credentials, evaluates policies, and traces the call, but it passes the request and response through in the provider's native format.

## Choose how credentials are managed

The gateway resolves an upstream credential for every call. A workspace can use its own provider keys, Gateway Credits, or both. For every credential source and who bills it, see [Provider authentication](llm-gateway-provider-authentication.md#choose-a-credential-source).

## Understand workspace scope

A request uses the settings of the workspace that its API key belongs to. Each gateway setting has its own scope:

* **Provider keys**: Stored as workspace secrets. Each workspace that calls a provider needs its own copy of the key.
* **Model routes**: Configured per workspace. A [model route](llm-gateway-fallbacks.md), including a model alias, applies only to requests from API keys in the workspace where you configure it.
* **Traces**: Recorded in the workspace of the API key that made the request.
* **Model configurations**: Created in a workspace or for the whole organization. Organization-scoped configurations read provider keys from organization secrets. See [Custom model configurations](llm-gateway-model-configurations.md).
* **Policies**: Each [spend limit](llm-gateway-spend-policies.md), [rate limit](llm-gateway-rate-limit-policies.md), [model access policy](llm-gateway-model-access-policies.md), and [data policy](llm-gateway-data-policy.md) applies to the whole organization, one workspace, one user, or one API key.

## Check availability

The gateway runs on:

* LangSmith Cloud in every LangSmith region
* [Bring your own cloud (BYOC)](byoc.md), where it runs inside your data plane so that model requests and their traces stay in your VPC
* [Self-hosted](self-hosted.md) LangSmith

All three use the same API formats, model IDs, policies, and tracing. Only the hostname and path prefix differ. On self-hosted LangSmith earlier than application version 0.18.9 (Helm chart versions before 0.18.0-rc.22), managing policies requires `organization:manage` instead of `organization:gateway:manage`.

### Use a regional gateway

Replace `gateway.smith.langchain.com` with the hostname for your LangSmith region, and keep the same path for the API format you use:

| Region | Gateway hostname |
| - | - |
| GCP US | `gateway.smith.langchain.com` |
| GCP EU | `eu.gateway.smith.langchain.com` |
| GCP APAC | `apac.gateway.smith.langchain.com` |
| AWS US | `aws.gateway.smith.langchain.com` |

> [!NOTE]
>
> API keys from one region do not work on another region's gateway.

### Use a BYOC data plane

On BYOC, replace the gateway hostname with your [data plane endpoint](byoc-usage.md#find-your-data-plane-endpoint) and prefix the path with `/gateway`:

| API format | Base URL | Prompt endpoint |
| - | - | - |
| OpenAI Chat Completions | `https://<data_plane_host>/gateway/v1` | `POST /chat/completions` |
| Anthropic Messages | `https://<data_plane_host>/gateway` | `POST /v1/messages` |
| OpenAI Responses | `https://<data_plane_host>/gateway/v1` | `POST /responses` |

Authenticate with an API key scoped to a workspace in that data plane, sent in any header listed in [Send the key](llm-gateway-authentication.md#send-the-key). Provider secrets, model IDs, policies, and tracing behave the same as on Cloud.

> [!WARNING]
>
> Data planes are provisioned with a private endpoint by default, so you need private connectivity to reach the base URL, such as Tailscale, AWS PrivateLink, or VPC peering.

### Use a self-hosted installation

On self-hosted LangSmith, an administrator first [enables the gateway in the Helm chart](llm-gateway-self-hosted.md). Then replace the gateway hostname with your LangSmith hostname and prefix the path with `/gateway`:

| API format | Base URL | Prompt endpoint |
| - | - | - |
| OpenAI Chat Completions | `https://<your-hostname>/gateway/v1` | `POST /chat/completions` |
| Anthropic Messages | `https://<your-hostname>/gateway` | `POST /v1/messages` |
| OpenAI Responses | `https://<your-hostname>/gateway/v1` | `POST /responses` |

Authenticate with an API key scoped to a workspace in your installation, sent in any header listed in [Send the key](llm-gateway-authentication.md#send-the-key).

## See also

* [Send your first LLM Gateway request](llm-gateway-first-request.md): make your first request and view its trace.
* [Set up the LLM Gateway](llm-gateway-admin-setup.md): add provider keys, grant developer access, and set policies.
* [API formats](llm-gateway-api-formats.md): use Chat Completions, Messages, or Responses through the standard endpoint.
* [View LLM Gateway traces](llm-gateway-traces.md): see where gateway traces appear and who can view them.

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/llm-gateway-how-it-works.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
