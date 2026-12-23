---
title: "Chat model integrations"
description: "Integrate with chat models using LangChain JavaScript."
source: "https://docs.langchain.com/oss/javascript/integrations/chat"
category: "docs"
tags: [docs, javascript, integrations, chat]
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

# Chat model integrations

> Integrate with chat models using LangChain JavaScript.

[Chat models](../langchain/models.md) are language models that use a sequence of [messages](../langchain/messages.md) as inputs and return messages as outputs (as opposed to plaintext) (Older models that do not follow the chat model interface and instead use an interface that takes a string as input and returns a string as output. These models typically do not include the prefix 'Chat' in their name or include 'LLM' as a suffix.).

## Install and use

> [!TIP]
>
> See [this section for general instructions on installing LangChain packages](../langchain/install.md).

> [accordion] OpenAI
>
> Install:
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
> import { ChatOpenAI } from "@langchain/openai";
>
> const model = new ChatOpenAI({ model: "gpt-5.4-mini" });
```
>
```javascript
> await model.invoke("Hello, world!")
```

> [accordion] Anthropic
>
> Install:
>
**npm**

```bash
> npm i @langchain/anthropic @langchain/core
```
>
**yarn**

```bash
> yarn add @langchain/anthropic @langchain/core
```
>
**pnpm**

```bash
> pnpm add @langchain/anthropic @langchain/core
```
>
> Add environment variables:
>
```bash
> ANTHROPIC_API_KEY=your-api-key
```
>
> Instantiate the model:
>
```typescript
> import { ChatAnthropic } from "@langchain/anthropic";
>
> const model = new ChatAnthropic({
> model: "claude-sonnet-4-6",
> temperature: 0
> });
```
>
```javascript
> await model.invoke("Hello, world!")
```

> [accordion] Google Gemini
>
> Install:
>
**npm**

```bash
> npm install @langchain/google @langchain/core
```
>
**yarn**

```bash
> yarn add @langchain/google @langchain/core
```
>
**pnpm**

```bash
> pnpm add @langchain/google @langchain/core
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
> import { ChatGoogle } from "@langchain/google";
>
> const model = new ChatGoogle("gemini-4-hydrogen");
```
>
```javascript
> await model.invoke("Hello, world!")
```

> [accordion] MistralAI
>
> Install:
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
> import { ChatMistralAI } from "@langchain/mistralai";
>
> const model = new ChatMistralAI({
> model: "mistral-large-latest",
> temperature: 0
> });
```
>
```javascript
> await model.invoke("Hello, world!")
```

> [accordion] Groq
>
> Install:
>
**npm**

```bash
> npm install @langchain/groq @langchain/core
```
>
**yarn**

```bash
> yarn add @langchain/groq @langchain/core
```
>
**pnpm**

```bash
> pnpm add @langchain/groq @langchain/core
```
>
> Add environment variables:
>
```bash
> GROQ_API_KEY=your-api-key
```
>
> Instantiate the model:
>
```typescript
> import { ChatGroq } from "@langchain/groq";
>
> const model = new ChatGroq({
> model: "openai/gpt-oss-120b",
> temperature: 0
> });
```
>
```javascript
> await model.invoke("Hello, world!")
```

## Featured models

> [!NOTE]
>
> **While these LangChain classes support the indicated advanced feature**, you may need to refer to provider-specific documentation to learn which hosted models or backends support the feature.

| Model | Stream | [Tool Calling](../langchain/tools.md) | [`withStructuredOutput()`](../langchain/models.md#structured-output) | [`Multimodal`](../langchain/messages.md#multimodal) | Downloads |
| :- | :- | :- | :- | :- | :- |
| [`ChatOpenAI`](chat/openai.md) | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/openai?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/openai) |
| [`ChatAnthropic`](chat/anthropic.md) | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/anthropic?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/anthropic) |
| [`ChatBedrockConverse`](chat/bedrock_converse.md) | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/aws?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/aws) |
| [`ChatGoogle`](chat/google.md) | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/google?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/google) |
| [`ChatOllama`](chat/ollama.md) | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/ollama?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/ollama) |
| [`ChatMistralAI`](chat/mistral.md) | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/mistralai?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/mistralai) |
| [`ChatGroq`](chat/groq.md) | ✅ | ✅ | ✅ | ❌ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/groq?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/groq) |
| [`ChatXAI`](chat/xai.md) | ✅ | ✅ | ✅ | ❌ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/xai?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/xai) |
| [`ChatCohere`](chat/cohere.md) | ✅ | ✅ | ✅ | ❌ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/cohere?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/cohere) |
| [`ChatCloudflareWorkersAI`](chat/cloudflare_workersai.md) | ✅ | ❌ | ❌ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/cloudflare?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/cloudflare) |
| [`ChatFireworks`](chat/fireworks.md) | ✅ | ✅ | ✅ | ❌ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/fireworks?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/fireworks) |
| [`ChatTogetherAI`](chat/togetherai.md) | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/together-ai?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/together-ai) |
| [`ChatPerplexity`](chat/perplexity.md) | ✅ | ❌ | ✅ | ❌ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/perplexity?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/perplexity) |

See the [full list of chat model integrations](#all-chat-models) below for more options.

## Routers & proxies

Routers and proxies give you access to models from multiple providers through a single API and credential. They can simplify billing, let you switch between models without changing integrations, and offer features like automatic fallbacks.

| Provider | Integration | Description |
| - | - | - |
| [OpenRouter](https://openrouter.ai/) | [`ChatOpenRouter`](chat/openrouter.md) | Unified access to models from OpenAI, Anthropic, Google, Meta, and more |
| [Vercel AI Gateway](https://vercel.com/docs/ai-gateway) | [`ChatOpenAI`](chat/vercel-ai-gateway.md) | Unified access to models from OpenAI, Anthropic, Google, and more, with provider fallbacks and spend tracking |

## Chat Completions API

Certain model providers offer endpoints that are compatible with OpenAI's (legacy) [Chat Completions API](https://platform.openai.com/docs/guides/completions). In such case, you can use [`ChatOpenAI`](chat/openai.md) with a custom `base_url` to connect to these endpoints. Note that features built on top of the Chat Completions API may not be fully supported by `ChatOpenAI`; in such cases, consider using a provider-specific class if available.

## All chat models

| Model | Stream | [Tool Calling](../langchain/tools.md) | [`withStructuredOutput()`](../langchain/models.md#structured-output) | [`Multimodal`](../langchain/messages.md#multimodal) | Downloads |
| :- | :- | :- | :- | :- | :- |
| [`AzureChatOpenAI`](chat/azure.md) | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/openai?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/openai) |
| [`ChatOpenAI`](chat/openai.md) | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/openai?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/openai) |
| [`ChatAnthropic`](chat/anthropic.md) | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/anthropic?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/anthropic) |
| [`ChatBedrockConverse`](chat/bedrock_converse.md) | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/aws?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/aws) |
| [`ChatGoogleGenerativeAI`](chat/google_generative_ai.md) | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/google-genai?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/google-genai) |
| [`ChatVertexAI`](chat/google_vertex_ai.md) | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/google-vertexai?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/google-vertexai) |
| [`ChatGoogle`](chat/google.md) | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/google?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/google) |
| [`ChatOllama`](chat/ollama.md) | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/ollama?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/ollama) |
| [`ChatMistralAI`](chat/mistral.md) | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/mistralai?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/mistralai) |
| [`ChatGroq`](chat/groq.md) | ✅ | ✅ | ✅ | ❌ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/groq?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/groq) |
| [`ChatXAI`](chat/xai.md) | ✅ | ✅ | ✅ | ❌ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/xai?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/xai) |
| [`ChatCohere`](chat/cohere.md) | ✅ | ✅ | ✅ | ❌ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/cohere?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/cohere) |
| [`ChatOpenRouter`](chat/openrouter.md) | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/openrouter?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/openrouter) |
| [`ChatDeepSeek`](chat/deepseek.md) | ✅ | ✅ | ✅ | ❌ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/deepseek?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/deepseek) |
| [`ChatCerebras`](chat/cerebras.md) | ✅ | ✅ | ✅ | ❌ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/cerebras?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/cerebras) |
| [`ChatCloudflareWorkersAI`](chat/cloudflare_workersai.md) | ✅ | ❌ | ❌ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/cloudflare?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/cloudflare) |
| [`ChatBaiduQianfan`](chat/baidu_qianfan.md) | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/baidu-qianfan?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/baidu-qianfan) |
| [`ChatFireworks`](chat/fireworks.md) | ✅ | ✅ | ✅ | ❌ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/fireworks?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/fireworks) |
| [`ChatTogetherAI`](chat/togetherai.md) | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/together-ai?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/together-ai) |
| [`ChatWatsonx`](chat/ibm.md) | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/ibm?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/ibm) |
| [`ChatPerplexity`](chat/perplexity.md) | ✅ | ❌ | ✅ | ❌ | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/perplexity?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/perplexity) |
| [`ChatYandexGPT`](chat/yandex.md) | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/yandex?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/yandex) |
| [`ChatExaone`](https://github.com/ykoh42/exaone-integrations/tree/main/packages/langchain-exaone-ts) | ✅ | ✅ | ✅ | ❌ | [  ![Downloads per month](https://img.shields.io/npm/dm/langchain-exaone?style=flat-square\&label=%20&)](https://www.npmjs.com/package/langchain-exaone) |
| [`ChatC0mpute`](https://github.com/profullstack/langchain-c0mpute#readme) | ✅ | ✅ | ❌ | ❌ | [  ![Downloads per month](https://img.shields.io/npm/dm/@profullstack/langchain-c0mpute?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@profullstack/langchain-c0mpute) |
| [`ChatInterfaze`](https://interfaze.ai/docs) | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@interfaze-ai/langchain?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@interfaze-ai/langchain) |
| [`ChatWebLLM`](https://github.com/ykoh42/web-llm-adapters/blob/main/packages/langchain-web-llm/README.md) | ✅ | ✅ | ✅ | | [  ![Downloads per month](https://img.shields.io/npm/dm/langchain-web-llm?style=flat-square\&label=%20&)](https://www.npmjs.com/package/langchain-web-llm) |
| [`ChatBelcore`](https://github.com/terracore-kr/belcore-integrations#langchainjs) | | ❌ | ❌ | | [  ![Downloads per month](https://img.shields.io/npm/dm/@belcore/langchain?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@belcore/langchain) |
| [`ChatLeanroute`](https://leanroute.dev/docs/integrations/langchain) | ✅ | ✅ | ✅ | | [  ![Downloads per month](https://img.shields.io/npm/dm/@leanroute/langchain?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@leanroute/langchain) |
| [`ChatDiffbot`](https://github.com/diffbot/langchain-diffbot-typescript) | ✅ | ❌ | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@diffbot/langchain?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@diffbot/langchain) |
| [`ChatObscurify`](https://github.com/Obscurify-ai/langchain-obscurify) | ✅ | ✅ | ✅ | | [  ![Downloads per month](https://img.shields.io/npm/dm/@obscurify/langchain?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@obscurify/langchain) |
| [`ChatEmpirioLabs`](https://docs.empiriolabs.ai/integrations#langchain) | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@empiriolabs/langchain?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@empiriolabs/langchain) |
| [`ChatKServe`](https://gitlab.com/bitkaio/langchain/kserve-provider) | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@bitkaio/langchain-kserve?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@bitkaio/langchain-kserve) |
| [`RecallToolkit`](https://recallmem.dev/guides/langchain) | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@recall-memory/langchain?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@recall-memory/langchain) |
| [`ChatSCX`](https://scx.ai/) | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@scx-ai/langchain?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@scx-ai/langchain) |
| [`Auxen`](https://auxen.ai) | ✅ | ✅ | ✅ | ❌ | N/A |
| [`FakeListChatModel`](chat/fake.md) | | | | | N/A |
| [`Tuning Engines`](https://www.tuningengines.com/) | ✅ | ✅ | ✅ | ❌ | N/A |

> [!NOTE]
>
> If you'd like to contribute an integration, see [Contributing integrations](../contributing.md#add-a-new-integration).

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/chat/index.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
