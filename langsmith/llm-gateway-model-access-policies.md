---
title: "Model access policies"
description: "Control which model providers and models are accessible through the LLM Gateway."
source: "https://docs.langchain.com/langsmith/llm-gateway-model-access-policies"
category: "docs"
tags: [docs, langsmith, llm-gateway-model-access-policies]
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

# Model access policies

> Control which model providers and models are accessible through the LLM Gateway.

> [!NOTE]
>
> The LLM Gateway is in [beta](release-stages.md).

A model access policy defines which providers and models are permitted through the [LLM Gateway](llm-gateway.md). The gateway blocks requests for providers or models the policy does not include, returning a `403` response with a body that names the blocking policy:

```json
{"type":"error","error":{"message":"request blocked by gateway policies: <POLICY_NAME>"}}
```

When the client and the model use different API formats, such as a Chat Completions request for an Anthropic model, the gateway returns the error in the client's format. An OpenAI-format client receives an `error` object with `type` set to `permission_error`.

If no policy applies, all providers and models are available.

## Policy dimensions

A model access policy is scoped to one subject tier:

| Scope | Applies to |
| - | - |
| **Organization** | All users and workspaces in the organization |
| **User group** | Members of a user group |
| **Workspace** | All users in a workspace |
| **Agent** (API only) | The selected agents, environments, or both |
| **User** | A single user |
| **API key** | A single API key |

To create a model access policy with **Agent** scope, send `POST /v1/platform/gateway-policies` to the [LangSmith REST API](smith-api-ref.md). Set these fields in the request body:

* **`name`**: A name for the policy.
* **`policy_type`**: `model_access`.
* **`action`**: `block`.
* **`subject_matchers`**: A list of `key` and `value` pairs. For `agent_uuid`, use the lowercase `agent_uuid` returned by `GET /api/v1/agents/{agent_id}`, not the public agent ID. For `agent_environment`, use `LOCAL`, `DEVELOPMENT`, `STAGING`, or `PRODUCTION`. Specify either key or both. To narrow an environment-only policy to one workspace, add one `workspace_id` matcher.
* **`config.providers`**: A list with at least one provider entry. Set each entry’s `provider` to its provider ID, or `custom` for saved model configurations. Set `access` to `all` or `selected`. With `selected`, include `allowed_models` with at least one model ID (or an exact configuration name for `custom`). With `all`, omit `allowed_models`.

## Policy overrides

Policy overrides let you grant a more specific subject different access than the broader default. A common case is giving one API key access to a premium model that is not available to the rest of the organization.

When a request matches policies at multiple tiers, only the most specific tier applies. The order from most to least specific is:

1. API key
2. User
3. Agent in a selected environment
4. Agent across all environments
5. Workspace in a selected environment
6. Workspace alone or environment alone (same tier)
7. User group
8. Organization

The winning tier replaces the broader tiers. For example, if the organization policy permits OpenAI and Anthropic, and an API key policy permits only OpenAI and Gemini, requests using that key can access OpenAI and Gemini only.

If multiple policies match at the same tier, a model must be permitted by all of them to be accessible. For a caller in multiple user groups, the matching group allowlists intersect unless a matching policy at a more specific tier replaces the group tier. The error names only the policy that rejected the model.

## Allowed providers and models

A model access policy lists one or more providers, each with an access mode:

* **All models**: Every model the provider offers is permitted.
* **Selected models**: Only the models you specify are permitted. At least one model is required.

Under **Selected models**, the gateway also blocks a request whose model it cannot read, such as a request with no `model` field, a `model` that is not a string, or a `model` field sent twice.

### Allow saved model configurations

A request that calls a saved [model configuration](llm-gateway-model-configurations.md) as `custom/<name>`, or a route that falls back to one, is blocked unless the policy lists the **Model configurations** provider. This provider uses the same two access modes, but **Selected** takes configuration names, matched exactly, instead of model IDs. Names resolve in the workspace of the calling API key, so one entry on an organization-level policy applies to each workspace's own configurations.

### Check routed models

When a request matches a [model route](llm-gateway-fallbacks.md), the gateway checks each model it calls against model access policies:

* **Requested model**: The gateway checks the model ID in the request before it calls any model. If a policy blocks it, the request fails with `403` and no fallback runs.
* **Model aliases**: The gateway does not check the `alias/<name>` ID itself. Model access policies have no entry for aliases.
* **Route models**: Each fallback or weighted model is checked when the gateway calls it. A provider model needs its provider in the policy, and a saved model configuration needs the **Model configurations** provider. A blocked model returns `403` to the route, which moves on to the next model only if `403` is one of the route's [fallback triggers](llm-gateway-fallbacks.md#chain-components). Otherwise, the client receives the `403`.

## Create a model access policy

> [!WARNING]
>
> Creating and managing policies requires `organization:gateway:manage` permission. Organization Admins and Organization Operators have it by default. For what each organization role can do, see [Organization roles](rbac.md#organization-roles). Selecting a user group also requires `organization:user-groups:read`; see [User Groups](user-groups.md) for availability and setup.

1. Go to **LLM Gateway** and select the **Model Access** tab.
2. Click **+ Model Access**.
3. Under **Applies to**, select the scope and the subjects the policy applies to.
4. Under **Allowed providers and models**, turn on each provider to permit and choose its access mode. Providers are off by default, so any provider you leave off is blocked.
5. Click **Create model access**.

Policies take effect immediately.

## See also

* [Run a request in the Simulator](llm-gateway-first-request.md#run-a-request-in-the-simulator): test a policy by requesting a model it blocks.
* [Spend policies](llm-gateway-spend-policies.md): set cost caps on LLM usage.
* [Rate limit policies](llm-gateway-rate-limit-policies.md): limit request or token throughput.
* [Header-based policies](llm-gateway-header-policies.md): narrow a policy to requests that carry a specific custom request header value.
* [Data policies](llm-gateway-data-policy.md): add data protection policies.

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/llm-gateway-model-access-policies.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
