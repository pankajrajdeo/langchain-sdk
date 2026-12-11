---
title: "Build a chat UI"
description: "Connect a chat UI to your agent with useStream and a component library such as AI Elements or CopilotKit"
source: "https://docs.langchain.com/oss/javascript/langgraph/ui"
category: "docs"
tags: [docs, javascript, langgraph, ui]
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

# Build a chat UI

> Connect a chat UI to your agent with useStream and a component library such as AI Elements or CopilotKit

Connect your agent to a chat UI with [`useStream`](https://reference.langchain.com/javascript/langchain-react/index/useStream), then render it with one of the component libraries below. `useStream` works with both [local](studio.md#set-up-local-agent-server) and [deployed](deploy.md) agents. For patterns like tool calls, human-in-the-loop, and time travel, see the [frontend overview](frontend/overview.md).

## Component libraries

> [card] [AI Elements](../langchain/frontend/integrations/ai-elements.md)
>
> Composable shadcn/ui-based components for AI chat. Drop in `Conversation`, `Message`, `Tool`, and `Reasoning` and wire them directly to `stream.messages`.

> [card] [CopilotKit](../langchain/frontend/integrations/copilotkit.md)
>
> Full AI chat runtime with structured generative UI support. Add a custom CopilotKit endpoint to your LangGraph deployment, then render dynamic component trees in React.

> [card] [assistant-ui](../langchain/frontend/integrations/assistant-ui.md)
>
> Headless React framework with a full runtime layer. Bridge `useStream` to `AssistantRuntimeProvider` via the `useExternalStoreRuntime` adapter.

> [card] [OpenUI](../langchain/frontend/integrations/openui.md)
>
> Generative UI library that lets the agent produce complete, interactive dashboards in a declarative component DSL. Purpose-built for data-rich, report-style UIs.

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/langgraph/ui.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
