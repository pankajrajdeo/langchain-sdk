---
title: "Send your first LLM Gateway request"
description: "Send your first request through the LLM Gateway from the Simulator, call the gateway from your code, and view the request's trace."
source: "https://docs.langchain.com/langsmith/llm-gateway-first-request"
category: "docs"
tags: [docs, langsmith, llm-gateway-first-request]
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

# Send your first LLM Gateway request

> Send your first request through the LLM Gateway from the Simulator, call the gateway from your code, and view the request's trace.

> [!NOTE]
>
> The LLM Gateway is in [beta](release-stages.md).

The [LLM Gateway](llm-gateway.md) calls models across providers through one endpoint. In your code, use one [LangSmith API key](create-account-api-key.md) and change the model ID to switch providers. The gateway traces model calls and applies your organization's [policies](llm-gateway-admin-setup.md#optional-set-policies).

Follow the steps on this page to send a request from the Simulator in the LangSmith UI, send the same request from your code, and view its trace in LangSmith.

> [!TIP]
>
> This page is for developers sending requests through the gateway. If you are setting up the gateway for your organization, start with [Set up the LLM Gateway](llm-gateway-admin-setup.md).
>
> To send your first request with a guided flow instead of the Simulator steps below, go to **LLM Gateway** and select the **Getting Started** tab.

## Before you begin

Before you send your first request, make sure you have the following:

* **Membership in a LangSmith organization on a paid plan.** On the Developer plan, the Simulator offers only LangChain-hosted models, which bill [Gateway Credits](llm-gateway-credits.md) instead of using a provider key.
* **An API key for a model provider**, unless your workspace already has one. The Simulator shows which providers are already set up.
* **A workspace-scoped LangSmith API key**, to call the gateway from your code. The workspace determines which provider keys and policies apply. A [personal access token (PAT)](llm-gateway-authentication.md#choose-a-key-type) uses its default workspace. A service key must be scoped to a single workspace. For details, see [Use a workspace-scoped key](llm-gateway-authentication.md#use-a-workspace-scoped-key).

## Run a request in the Simulator

The Simulator sends a sample request through the gateway from your browser, so you can confirm your keys and model work before you change any code.

The Simulator can authenticate requests with your signed-in LangSmith session. If it prompts for a gateway key, use a workspace-scoped LangSmith API key. Your provider key stays in LangSmith as a [workspace secret](llm-gateway-provider-authentication.md#add-a-provider-key).

To run a request:

1. In [LangSmith](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-llm-gateway-first-request), go to **LLM Gateway** and select the **Simulator** tab.
2. Under **Model routing**, select a model.
3. Click **Run request**. If the provider key is missing and you can manage workspace secrets, the Simulator prompts you to add it before sending the request. If you do not have that permission, ask a workspace admin to add the key before you can run the request.

The response appears below the request. If the request fails, note the error, and see [Troubleshooting](#troubleshooting).

## Send a request from your code

Compared with calling a provider directly, a gateway request changes two things:

* The base URL points at the gateway instead of the provider's API.
* The API key is your LangSmith API key instead of the provider's key.

To send a request:

1. Set your LangSmith API key and the gateway's base URL in your environment:

```bash
   export LANGSMITH_API_KEY="lsv2_..."
   export LANGSMITH_GATEWAY_BASE_URL="https://gateway.smith.langchain.com/v1"
```

   The example uses the US gateway. For another region, replace the hostname with your [regional gateway](llm-gateway-how-it-works.md#use-a-regional-gateway). On [BYOC](llm-gateway-how-it-works.md#use-a-byoc-data-plane), use your data plane URL followed by `/gateway/v1`. On [self-hosted LangSmith](llm-gateway-self-hosted.md#make-your-first-call), use your LangSmith URL followed by `/gateway/v1`.

2. [List the models](llm-gateway-api-formats.md#list-models) you can call:

```bash
   curl "$LANGSMITH_GATEWAY_BASE_URL/models" \
       -H "Authorization: Bearer $LANGSMITH_API_KEY"
```

   Each `id` in the response is a model ID. The list reflects your workspace's provider keys and model access policies.

3. Send a request. Replace `<MODEL_ID>` with a chat model ID from the list, such as the model you tested in the Simulator:

```bash
   curl "$LANGSMITH_GATEWAY_BASE_URL/chat/completions" \
       -H "Authorization: Bearer $LANGSMITH_API_KEY" \
       -H "Content-Type: application/json" \
       -d '{"model":"<MODEL_ID>","messages":[{"role":"user","content":"Explain what an LLM gateway does in one sentence."}]}'
```

   A successful request returns a JSON response that contains a one-sentence answer. If it fails instead, see [Fix authentication errors](llm-gateway-authentication.md#fix-authentication-errors).

> [!TIP]
>
> This request uses the Chat Completions [API format](llm-gateway-api-formats.md). For the same request in Python or TypeScript, or in the Anthropic Messages or Responses format, select the format and language in the Simulator, then click the copy icon. The copied code uses your deployment's gateway URL, but it does not use your browser session. Set `LANGSMITH_API_KEY` before running it.

[LangChain](../langchain/overview.md) chat models and [Deep Agents](../deepagents/overview.md) need no code changes. Set `LANGSMITH_GATEWAY` to `true` alongside `LANGSMITH_API_KEY`, and every supported chat model in the process calls the gateway in its provider's native API format. For details, see [Direct model access](llm-gateway-direct-model-access.md#configure-langchain-and-deep-agents).

## View the trace

In the Simulator, click **View trace** next to the response. Requests from your code appear in the same **Traces** tab of **LLM Gateway**. By default, a trace records metadata such as token counts and cost. For more information, see [View LLM Gateway traces](llm-gateway-traces.md).

## Troubleshooting

For `401` and `403` errors, see [Fix authentication errors](llm-gateway-authentication.md#fix-authentication-errors). For `424` errors, see [Fix provider credential errors](llm-gateway-provider-authentication.md#fix-provider-credential-errors).

The Simulator signals missing permissions without an error code:

| Symptom | Cause | Fix |
| - | - | - |
| No **Run request** button | You lack the `gateway:invoke` permission. | Ask a workspace admin to grant it. |
| The Simulator asks you to contact an admin | You lack permission to add provider keys. | Ask a workspace admin to add the provider key. |

## Next steps

Now that you can send requests through the gateway, explore its other capabilities:

* [Set a spend limit](llm-gateway-spend-policies.md): cap spend by organization, workspace, API key, or user.
* [Configure model routing](llm-gateway-fallbacks.md): set up backup models in the **Model Routing** tab.
* [API formats](llm-gateway-api-formats.md): send Chat Completions, Messages, or Responses requests.
* [Set up coding agents](llm-gateway-coding-agents.md): route Claude Code, Codex, Gemini CLI, or Deep Agents Code through the gateway.
* [Gateway Credits](llm-gateway-credits.md): call LangChain-hosted models without a provider key.

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/llm-gateway-first-request.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
