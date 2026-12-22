---
title: "Decision model integrations"
description: "Integrate with decision models using LangChain JavaScript."
source: "https://docs.langchain.com/oss/javascript/integrations/decision_models"
category: "docs"
tags: [docs, javascript, integrations, decision_models]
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

# Decision model integrations

> Integrate with decision models using LangChain JavaScript.

[Decision models](../langchain/decision-models.md) answer typed questions about text, messages, or structured state. Most provider packages implement LangChain's [`BaseDecisionModel`](https://reference.langchain.com/javascript/langchain-core/decisions/BaseDecisionModel) interface so you can swap classifiers without rewriting application code. `OpenAIDecisions` is the exception: it uses the native OpenAI Decisions request shape as a `Runnable` instead.

## All decision models

| Provider | Package | Integration | Description |
| - | - | - | - |
| [TypeSafe](providers/typesafe.md) | `@langchain/typesafe` | [`TypeSafeClassifier`](providers/typesafe.md) | System One decision models with calibrated probabilities. |
| [OpenAI](providers/openai.md) | `@langchain/openai` | [`OpenAIDecisions`](decision_models/openai.md) | Native OpenAI Decisions API request and response format; does not implement `BaseDecisionModel`. |
| [Google](providers/google.md) | `@langchain/google` | [`GoogleClassifier`](decision_models/google_generative_ai.md) | Gemini Decisions API for routing, classification, and review. |

> [!NOTE]
>
> To contribute a decision model, see [Implement a decision model integration](../contributing/implement-langchain.md#decision-models).

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/decision_models/index.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
