---
title: "ToolSearchMiddleware"
description: "Let the model search a tool catalog and load only the tools it finds."
source: "https://reference.langchain.com/python/langchain/agents/middleware/tool_search/ToolSearchMiddleware"
category: "reference"
tags: [reference, langchain, agents, middleware, tool_search, toolsearchmiddleware]
---

# ToolSearchMiddleware

> **Class** in `langchain`

📖 [View in docs](https://reference.langchain.com/python/langchain/agents/middleware/tool_search/ToolSearchMiddleware)

Let the model search a tool catalog and load only the tools it finds.

Searchable tools are hidden from the model until a `tool_search` call returns
them. Loaded tools are never unloaded.

With `loading="bind"`, loaded tools become ordinary tools, appended to the
tool list.

With `loading="dispatch"`, the tool list never changes on any model. The search
result carries each found tool's schema and the model runs one through
`call_tool(name, arguments)`. The call is recorded in state under the tool's
own name, so approval, limits and tracing treat it as a direct call.

With `loading=None`, the middleware only searches. The search result carries
each found tool's schema, the tool list never changes and there is no
`call_tool`. Use it when the model runs tools another way, such as from code.
List the middleware that runs them before this one, so it sees the hidden tools.

With `loading="native"`, Anthropic or OpenAI searches the catalog on the server.
No client search tools are registered. A step with an empty catalog adds no
search tool, so it runs on any provider.

Changing providers mid-thread does not convert native tool search history:
`server_tool_use`, `tool_search_tool_result`, and `tool_search_call` blocks
are not translated between providers.

Place this middleware after any middleware that swaps the model, and before
prompt caching, so it shapes the final request.

A `searchable_tools` callable defines the entire catalog, ignoring deferral
flags. Without a callable, flags and static entries are applied to the tools
available at each step. A flag added only to the model request can hide a tool
without making it searchable. Use a callable for per-request gating or deferral.

Hiding a tool is not access control. Enforce authorization in `wrap_tool_call`
(or `awrap_tool_call`) even for tools the agent already knows. Use the same
hooks in outer middleware to run catalog tools not registered on the agent.

!!! warning

    Experimental. The retriever signature may change.

## Signature

```python
ToolSearchMiddleware(
    self,
    *,
    retriever: ToolRetriever | None = None,
    searchable_tools: Sequence[str | BaseTool] | SearchableToolsFn[ContextT] | None = None,
    loading: Literal['bind', 'dispatch', 'native'] | None = 'bind',
    format_results: Callable[[Sequence[SearchHit], Literal['bind', 'dispatch'] | None], str | list[str | dict[str, Any]]] | None = None,
    search_tool_name: str = SEARCH_TOOL_NAME,
    search_tool_description: str | None = None,
)
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `retriever` | `ToolRetriever \| None` | No | Ranks searchable tools for client-side search. Defaults to `BM25ToolRetriever`. Do not set a retriever for `"native"`. (default: `None`) |
| `searchable_tools` | `Sequence[str \| BaseTool] \| SearchableToolsFn[ContextT] \| None` | No | Names of registered tools to make searchable, in addition to tools whose `extras` set `defer_loading`. A tool object counts as its name. Alternatively, a sync or async callable of `(state, runtime)` defining the entire catalog, which may include tools not registered on the agent. Both model and tool calls pass the graph `Runtime`, with `context` and `store`. Return the same gated tools in both contexts. Async callables require the async agent API. (default: `None`) |
| `loading` | `Literal['bind', 'dispatch', 'native'] \| None` | No | How the model reaches a found tool. `"bind"` makes it an ordinary tool. `"dispatch"` keeps the tool list fixed and runs it through `call_tool`. `None` keeps the tool list fixed and adds no way to run it. `"native"` uses provider search. (default: `'bind'`) |
| `format_results` | `Callable[[Sequence[SearchHit], Literal['bind', 'dispatch'] \| None], str \| list[str \| dict[str, Any]]] \| None` | No | Customize model-visible search content from the ranked hits and loading mode. Defaults to the built-in layout. The message artifact always contains tool names. Native search does not call it. (default: `None`) |
| `search_tool_name` | `str` | No | Name the model calls to search. (default: `SEARCH_TOOL_NAME`) |
| `search_tool_description` | `str \| None` | No | Description shown to the model. `None` uses the built-in description for the loading mode. (default: `None`) |

## Extends

- `AgentMiddleware[ToolSearchState[ResponseT], ContextT, ResponseT]`

## Constructors

```python
__init__(
    self,
    *,
    retriever: ToolRetriever | None = None,
    searchable_tools: Sequence[str | BaseTool] | SearchableToolsFn[ContextT] | None = None,
    loading: Literal['bind', 'dispatch', 'native'] | None = 'bind',
    format_results: Callable[[Sequence[SearchHit], Literal['bind', 'dispatch'] | None], str | list[str | dict[str, Any]]] | None = None,
    search_tool_name: str = SEARCH_TOOL_NAME,
    search_tool_description: str | None = None,
) -> None
```

| Name | Type |
|------|------|
| `retriever` | `ToolRetriever \| None` |
| `searchable_tools` | `Sequence[str \| BaseTool] \| SearchableToolsFn[ContextT] \| None` |
| `loading` | `Literal['bind', 'dispatch', 'native'] \| None` |
| `format_results` | `Callable[[Sequence[SearchHit], Literal['bind', 'dispatch'] \| None], str \| list[str \| dict[str, Any]]] \| None` |
| `search_tool_name` | `str` |
| `search_tool_description` | `str \| None` |

## Properties

- `state_schema`
- `loading`
- `search_tool_name`
- `tools`
- `retriever`

## Methods

- [`prepare_request()`](https://reference.langchain.com/python/langchain/agents/middleware/tool_search/ToolSearchMiddleware/prepare_request)
- [`before_agent()`](https://reference.langchain.com/python/langchain/agents/middleware/tool_search/ToolSearchMiddleware/before_agent)
- [`wrap_model_call()`](https://reference.langchain.com/python/langchain/agents/middleware/tool_search/ToolSearchMiddleware/wrap_model_call)
- [`awrap_model_call()`](https://reference.langchain.com/python/langchain/agents/middleware/tool_search/ToolSearchMiddleware/awrap_model_call)
- [`wrap_tool_call()`](https://reference.langchain.com/python/langchain/agents/middleware/tool_search/ToolSearchMiddleware/wrap_tool_call)
- [`awrap_tool_call()`](https://reference.langchain.com/python/langchain/agents/middleware/tool_search/ToolSearchMiddleware/awrap_tool_call)

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/46707462845632924d7f262f80ca8eac9cd3a557/libs/langchain_v1/langchain/agents/middleware/tool_search.py#L394)
