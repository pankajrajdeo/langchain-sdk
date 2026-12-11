---
title: "MULTIPLE_SUBGRAPHS"
description: "This error occurs when you call a subgraph inside a node multiple times, and the subgraph is compiled with checkpointer=True (continuations mode)."
source: "https://docs.langchain.com/oss/javascript/langgraph/errors/MULTIPLE_SUBGRAPHS"
category: "docs"
tags: [docs, javascript, langgraph, errors, multiple_subgraphs]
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

# MULTIPLE_SUBGRAPHS

This error occurs when you [call a subgraph inside a node](../use-subgraphs.md#call-a-subgraph-inside-a-node) multiple times, and the subgraph is compiled with `checkpointer=True` (continuations mode).

## Troubleshooting

Choose one of the following based on your requirements:

1. **Don't need interrupts?** Use `checkpointer: false` to opt out of checkpointing entirely:
```typescript
   const subgraph = subgraphBuilder.compile({ checkpointer: false });
```

2. **Need interrupts but not cross-invocation persistence?** Use the default inherited mode by omitting `checkpointer`:
```typescript
   const subgraph = subgraphBuilder.compile();
```
   Each invocation gets a unique namespace, so parallel execution works. The subgraph starts fresh each time but can use `interrupt()`.

3. **Need cross-invocation persistence?** Use `checkpointer: true`. LangGraph assigns each invocation a position-based namespace suffix (`calling_node`, `calling_node|1`, etc.) to prevent conflicts. For stable, name-based namespaces, wrap each subgraph with a unique node name — see [parallel subgraphs](../use-subgraphs.md#subgraph-persistence).

## Related

* [Subgraph persistence](../use-subgraphs.md#subgraph-persistence) — full comparison of checkpointer modes
* [Persistence](../persistence.md) — how checkpointers work in LangGraph

***

[Connect these docs](../../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/langgraph/errors/MULTIPLE_SUBGRAPHS.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
