---
title: "Test from the Playground"
description: "Test prompts and model configurations over datasets in the LangSmith Playground without writing code."
source: "https://docs.langchain.com/langsmith/test-from-playground"
category: "docs"
tags: [docs, langsmith, test-from-playground]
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

# Test from the Playground

> Test prompts and model configurations over datasets in the LangSmith Playground without writing code.

The [Playground](prompt-engineering-concepts.md#playground) provides an interface for iterating on and testing prompts and model configurations. Test a prompt or model configuration over a series of inputs to see how well it scores across different contexts or scenarios, without writing any code.

In the Playground you can:

* Change the model being used.
* Change the prompt template being used.
* Change the output schema.
* Change the tools available.
* Enter the input variables to run through the prompt template.
* Run the prompt through the model and observe the outputs.

To test a prompt or model configuration over a dataset and score the results, [run an evaluation from the Playground](run-evaluation-from-playground.md).

In the Playground, ask [Engine](ask-engine.md#prompt-engineering) to optimize prompts, generate tools, and create output schemas.

## See also

* [Prompt engineering concepts: Playground](prompt-engineering-concepts.md#playground)
* [Manage datasets in the application: From the Playground](manage-datasets-in-application.md#from-the-playground)
* [Run an evaluation from the Playground: Create an experiment in the Playground](run-evaluation-from-playground.md#create-an-experiment-in-the-playground)
* [Work on prompts with Engine](ask-engine.md#work-on-prompts)
* [Studio: Playground](observability-studio.md#playground)

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/test-from-playground.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
