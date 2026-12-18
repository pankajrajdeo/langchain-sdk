---
title: "Integrations"
description: "LangSmith provides integrations for a growing set of popular LLM providers and agent frameworks as well as Deep Agents, LangChain, and LangGraph. For setup and usage, refer to the guides listed on..."
source: "https://docs.langchain.com/langsmith/get-started-integrations"
category: "docs"
tags: [docs, langsmith, get-started-integrations]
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

# Integrations

[LangSmith](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-integrations) provides integrations for a growing set of popular [LLM providers](#llm-providers) and [agent frameworks](#agent-frameworks) as well as [Deep Agents](../deepagents/overview.md), [LangChain](../langchain/overview.md), and [LangGraph](../langgraph/overview.md). For setup and usage, refer to the guides listed on this page.

Before sending traces, [create an agent](create-an-agent.md) and choose its environment. Complete this setup once, then follow the tracing guide for your integration.

## LLM providers

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/bedrock.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=d6fc326f6c429075add5a742c87d12b1)

Amazon Bedrock

[Open](trace-bedrock.md)

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/anthropic.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=f681e2a9025c2e1104d4260c6b27d638)

Anthropic

[Open](trace-anthropic.md)

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/deepseek.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=5a11e956e2ba24fd746aebd929ee1a5e)

DeepSeek

[Open](trace-deepseek.md)

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/gemini.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=486f57c43a26c9661700c37d0f575c05)

Google Gemini

[Open](trace-with-google-gemini.md)

![](https://mintcdn.com/langchain-5e9cc07a/eKNgyvpoV_46lkUW/images/providers/light/litellm.svg?fit=max\&auto=format\&n=eKNgyvpoV_46lkUW\&q=85\&s=d129772f59f7a294213c74cc17e9b90e)

LiteLLM

[Open](trace-litellm.md)

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/mistral.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=2b060bfbf269ab1b7f41f3a835f7a0b6)

Mistral

[Open](trace-with-mistral.md)

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/openai.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=fb29ba01edf0644930f3eda68ab6c0c2)

OpenAI

[Open](trace-openai.md)

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/openai.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=fb29ba01edf0644930f3eda68ab6c0c2)

OpenAI-compatible APIs

[Open](trace-with-openai-compatible.md)

**Using LangChain?** LangChain provides a unified interface to 100+ LLM providers, which allows you to switch between models by setting environment variables. [Initialize a model](../langchain/models.md#initialize-a-model) and LangSmith will automatically trace your agent.

## Agent frameworks

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/autogen.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=4000da450d02b72ba1115c3dcdc2fde4)

AutoGen

[Open](trace-with-autogen.md)

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/claude.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=d3cae2da0f353a45594f57b7f2382aba)

Claude Agent SDK

[Open](trace-claude-agent-sdk.md)

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/claude.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=d3cae2da0f353a45594f57b7f2382aba)

Claude Managed Agents

[Open](trace-with-claude-managed-agents.md)

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/crewai.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=5f262e7fa86dc071770356a652ddee8f)

CrewAI

[Open](trace-with-crewai.md)

![](https://mintcdn.com/langchain-5e9cc07a/8njVp3mXF3LrAS1d/images/brand/docs-favicon.png?fit=max\&auto=format\&n=8njVp3mXF3LrAS1d\&q=85\&s=a61c2b4666f558992e1fd44750b08465)

Deep Agents

[Open](trace-deep-agents.md)

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/googleadk.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=b89f56d14d3d07aed99317fe34b20828)

Google ADK

[Open](trace-with-google-adk.md)

![](https://mintcdn.com/langchain-5e9cc07a/8njVp3mXF3LrAS1d/images/brand/docs-favicon.png?fit=max\&auto=format\&n=8njVp3mXF3LrAS1d\&q=85\&s=a61c2b4666f558992e1fd44750b08465)

LangChain

[Open](trace-with-langchain.md)

![](https://mintcdn.com/langchain-5e9cc07a/8njVp3mXF3LrAS1d/images/brand/docs-favicon.png?fit=max\&auto=format\&n=8njVp3mXF3LrAS1d\&q=85\&s=a61c2b4666f558992e1fd44750b08465)

LangGraph

[Open](trace-with-langgraph.md)

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/mastra.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=4a14d6600d2b99a511b09271f9a5b57e)

Mastra

[Open](trace-with-mastra.md)

[MCP](trace-with-mcp.md)

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/microsoft.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=9189910834f230f7f94115d88e7ec4bf)

Microsoft Agent \
Framework

[Open](trace-with-microsoft-agent-framework.md)

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/openai.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=fb29ba01edf0644930f3eda68ab6c0c2)

OpenAI Agents

[Open](trace-with-openai-agents-sdk.md)

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/opentelemetry.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=84b763868676d132f14cc4055525c34d)

OpenTelemetry

[Open](trace-with-opentelemetry.md)

![](https://mintcdn.com/langchain-5e9cc07a/z7oQGiHwXv52HwOy/images/providers/light/pydanticai.svg?fit=max\&auto=format\&n=z7oQGiHwXv52HwOy\&q=85\&s=0c399e2c9d65c77eeb5644d3d7f2dca5)

PydanticAI

[Open](trace-with-pydantic-ai.md)

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/microsoft.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=9189910834f230f7f94115d88e7ec4bf)

Semantic Kernel

[Open](trace-with-semantic-kernel.md)

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/bedrock.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=d6fc326f6c429075add5a742c87d12b1)

Strands Agents

[Open](trace-with-strands-agents.md)

![](https://mintcdn.com/langchain-5e9cc07a/z7oQGiHwXv52HwOy/images/providers/light/vercel.svg?fit=max\&auto=format\&n=z7oQGiHwXv52HwOy\&q=85\&s=76a0a441ec1730cb68635a19a2a29032)

Vercel AI SDK

[Open](trace-with-vercel-ai-sdk.md)

## Voice AI frameworks

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/openai.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=fb29ba01edf0644930f3eda68ab6c0c2)

OpenAI Realtime

[Open](trace-openai-realtime.md)

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/gemini.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=486f57c43a26c9661700c37d0f575c05)

Gemini Live

[Open](trace-gemini-live.md)

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/livekit.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=e8c6fd5de3893374c7b2b57c68f97de8)

Livekit

[Open](trace-with-livekit.md)

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/pipecat.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=91517611a27adb6cde1a46a81c76233d)

Pipecat

[Open](trace-with-pipecat.md)

## Developer tools

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/claude.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=d3cae2da0f353a45594f57b7f2382aba)

Claude Code

[Open](trace-claude-code.md)

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/openai.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=fb29ba01edf0644930f3eda68ab6c0c2)

OpenAI Codex

[Open](trace-with-codex.md)

![](https://mintcdn.com/langchain-5e9cc07a/oO5HjFJbtRKTB5uq/images/providers/light/opencode.svg?fit=max\&auto=format\&n=oO5HjFJbtRKTB5uq\&q=85\&s=25a9d6bd2ec68f699ff7d461b2922dad)

OpenCode

[Open](trace-with-opencode.md)

![](https://mintcdn.com/langchain-5e9cc07a/zsHfIJsc-kEYhUz3/images/providers/light/cursor.svg?fit=max\&auto=format\&n=zsHfIJsc-kEYhUz3\&q=85\&s=9f47067f77df66b7d003ad613ea8d7a6)

Cursor

[Open](trace-with-cursor.md)

![](https://mintcdn.com/langchain-5e9cc07a/5H6wIQpwbV6xDCmr/images/providers/light/devin.svg?fit=max\&auto=format\&n=5H6wIQpwbV6xDCmr\&q=85\&s=c56ef75e4bed732d5513aeac7a2e5a69)

Devin

[Open](trace-with-devin.md)

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/instructor.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=d9e2a38d8afcb3f166057e835d4717a7)

Instructor

[Open](trace-with-instructor.md)

![](https://mintcdn.com/langchain-5e9cc07a/r98TU0ib_rpHFZca/images/providers/light/n8n.svg?fit=max\&auto=format\&n=r98TU0ib_rpHFZca\&q=85\&s=4fa6a6e73885330613947815c52d1499)

n8n

[Open](trace-with-n8n.md)

![](https://mintcdn.com/langchain-5e9cc07a/4TrOZZ3BK2K-YJOg/images/providers/light/pi.svg?fit=max\&auto=format\&n=4TrOZZ3BK2K-YJOg\&q=85\&s=a7b450733e32c31c1052067940c4ad48)

Pi

[Open](trace-with-pi.md)

![](https://mintcdn.com/langchain-5e9cc07a/z7oQGiHwXv52HwOy/images/providers/light/temporal.svg?fit=max\&auto=format\&n=z7oQGiHwXv52HwOy\&q=85\&s=3c34b851e1be36297688e71ece797843)

Temporal

[Open](trace-with-temporal.md)

![](https://mintcdn.com/langchain-5e9cc07a/VoDejLXW9qn9e7mU/images/providers/light/vscode.svg?fit=max\&auto=format\&n=VoDejLXW9qn9e7mU\&q=85\&s=15987426cb92b1921d8d41f902df02ac)

VS Code Copilot

[Open](trace-with-vscode-copilot.md)

These coding agent integrations follow a shared [metadata contract](coding-agent-metadata-contract.md) that standardizes the trace fields they emit.

## Productivity

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/claude.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=d3cae2da0f353a45594f57b7f2382aba)

Claude Cowork

[Open](trace-claude-cowork.md)

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/integrations.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
