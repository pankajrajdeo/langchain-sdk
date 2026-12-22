---
title: "Set up the LLM Gateway"
description: "Set up the LLM Gateway for your organization by adding provider keys, granting permission to call the gateway, issuing API keys, and setting governance policies."
source: "https://docs.langchain.com/langsmith/llm-gateway-admin-setup"
category: "docs"
tags: [docs, langsmith, llm-gateway-admin-setup]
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

# Set up the LLM Gateway

> Set up the LLM Gateway for your organization by adding provider keys, granting permission to call the gateway, issuing API keys, and setting governance policies.

> [!NOTE]
>
> The LLM Gateway is in [beta](release-stages.md).

This page walks an admin through preparing the [LLM Gateway](llm-gateway.md) for their organization: connecting providers, granting access, issuing API keys, and setting policies. Complete the following sections in order. Each one links to the page that covers its topic in full.

> [!TIP]
>
> This page is for admins preparing the gateway for other users. To try the gateway yourself first, go to [Send your first LLM Gateway request](llm-gateway-first-request.md).

## Enable the gateway on self-hosted LangSmith

On self-hosted LangSmith, [enable the gateway in the Helm chart](llm-gateway-self-hosted.md) before the other steps. Skip this section on other deployments.

## Add provider keys

Adding a provider key requires [permission to manage secrets](rbac.md#workspace-roles) in that workspace.

The gateway calls each provider with a key stored as a secret in the workspace that the caller's API key belongs to. Add a key for each provider you route requests to, in each workspace whose API keys send those requests. The gateway does not fall back to organization provider keys for these calls. To cover many workspaces with one setup, use [workload identity federation](llm-gateway-provider-authentication.md#use-workload-identity-federation) saved for the organization. It applies to each workspace that has no credential of its own for that provider, except workspaces on a BYOC data plane.

Skip this section if you route requests only to [Gateway Credits](llm-gateway-credits.md) models, which need no provider key.

For the steps and the secret name each provider uses, see [Add a provider key](llm-gateway-provider-authentication.md#add-a-provider-key).

## Decide who can call the gateway

An API key needs the `gateway:invoke` and `workspaces:read` permissions to call the gateway. On plans without workspace roles, every user has both, so skip this section.

On the Enterprise plan, an [Organization Admin](rbac.md#organization-admin) assigns each user who calls the gateway a role that includes both permissions. For which built-in roles include them and how to create a custom role, see [Grant permission to call the gateway](llm-gateway-authentication.md#grant-permission-to-call-the-gateway).

## Decide how developers get API keys

Requests from code authenticate with a workspace-scoped LangSmith API key. Developers can create their own personal access token (PAT), which carries their role, or create one in the Simulator if prompted. For shared agents or a company-wide rollout through mobile device management (MDM), you can create service keys instead.

The key type also determines how the **Usage** tab can attribute spend. Requests made with a personal access token count toward a user, while requests made with a service key count only toward the key. If you plan to charge back LLM costs, see [Attribute spend for chargebacks](llm-gateway-monitoring.md#attribute-spend-for-chargebacks) before you issue keys.

For key types and scoping, see [Choose a key type](llm-gateway-authentication.md#choose-a-key-type). For coding agent rollouts, see [Set up coding agents](llm-gateway-coding-agents.md).

## Optional: Set policies

Creating policies requires the `organization:gateway:manage` permission, which Organization Admins and Organization Operators have by default. On self-hosted LangSmith earlier than application version 0.18.9 (Helm chart versions before 0.18.0-rc.22), it requires `organization:manage` instead.

Available policies:

| Policy | What it controls |
| - | - |
| [Spend limits](llm-gateway-spend-policies.md) | Hard caps at the organization, user group, workspace, API key, or user level. Your organization may already have a default limit on the **Policies** tab. |
| [Rate limits](llm-gateway-rate-limit-policies.md) | Request or token limits in a time window. |
| [Model access](llm-gateway-model-access-policies.md) | Which models users can call. |
| [Header-based policies](llm-gateway-header-policies.md) | Spend caps, rate limits, and model access scoped by a custom request header, such as a customer, tenant, or cost center identifier. |
| [Data policies](llm-gateway-data-policy.md) | PII and secret detection and redaction before requests reach the model, and whether request and response bodies are traced. |

On the Enterprise plan, creating, updating, and deleting policies is recorded in [audit logs](audit-logs.md).

## Optional: Configure model routing

A model route controls which models serve requests for a model ID in a workspace. Use a route to retry failed requests against backup models, split traffic across models, or give applications a model alias to call. Creating a route requires `organization:gateway:manage`.

For setup steps, which routing strategies your organization has, and how to test a route, see [Model routing](llm-gateway-fallbacks.md).

## Send a test request

To confirm the setup, follow [Send your first LLM Gateway request](llm-gateway-first-request.md). It sends a request from the Simulator and from code, and shows its trace. Share the same page with developers as their starting guide.

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/llm-gateway-admin-setup.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
