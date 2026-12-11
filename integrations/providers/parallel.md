---
title: "Parallel integrations"
description: "Integrate with Parallel using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/providers/parallel"
category: "docs"
tags: [docs, integrations, providers, parallel]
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

# Parallel integrations

> Integrate with Parallel using LangChain Python.

This page covers LangChain integrations with [Parallel](https://platform.parallel.ai/), plus a migration note for Parallel's Responses API.

## Installation and setup

The `Parallel` integration lives in its own [partner package](https://pypi.org/project/langchain-parallel/):

**pip**

```bash
pip install -U langchain-parallel
```

**uv**

```bash
uv add langchain-parallel
```

Set the `PARALLEL_API_KEY` environment variable to your Parallel API key. Sign up at [platform.parallel.ai](https://platform.parallel.ai) to obtain one.

## Web research

> [card] [Parallel Responses API](../chat/parallel.md)
>
> Call Parallel's OpenAI-compatible Responses API with the OpenAI SDK. Not a `langchain-parallel` chat model.

## Tools

> [card] [ParallelSearchTool](../tools/parallel_search.md)
>
> Search the web and get structured, LLM-optimized excerpts back.

> [card] [ParallelExtractTool](../tools/parallel_extract.md)
>
> Extract clean markdown content from a list of URLs.

> [card] [ParallelFindAllTool](../tools/parallel_findall.md)
>
> Discover entities that satisfy a set of boolean match conditions.

> [card] [Task API](../tools/parallel_task.md)
>
> Run research-grade tasks: single ad-hoc, deep research, batch enrichment. `ParallelTaskRunTool`, `ParallelDeepResearch`, `ParallelTaskGroup`, `ParallelEnrichment`.

> [card] [ParallelMonitor](../tools/parallel_monitor.md)
>
> Schedule a query on a recurring cadence and receive events when relevant new content shows up.

## Retrievers

> [card] [ParallelSearchRetriever](../retrievers/parallel.md)
>
> `BaseRetriever` over Parallel Search. Returns `list[Document]` for drop-in use in any RAG pipeline.

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/providers/parallel.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
