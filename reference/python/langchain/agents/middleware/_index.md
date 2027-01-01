---
title: "reference/python/langchain/agents/middleware"
description: "Index of 31 pages and 26 subdirectories under reference/python/langchain/agents/middleware."
category: "index"
tags: [index, reference, python, langchain, agents, middleware]
---

# reference/python/langchain/agents/middleware

31 pages here, 540 pages including subdirectories.

## Directories

- [_execution/](_execution/_index.md) - 30 pages
- [_redaction/](_redaction/_index.md) - 29 pages
- [_retry/](_retry/_index.md) - 6 pages
- [_trace_policy/](_trace_policy/_index.md) - 1 page
- [auto_mode/](auto_mode/_index.md) - 9 pages
- [context_editing/](context_editing/_index.md) - 18 pages
- [file_search/](file_search/_index.md) - 9 pages
- [human_in_the_loop/](human_in_the_loop/_index.md) - 52 pages
- [internal_call_transformer/](internal_call_transformer/_index.md) - 7 pages
- [model_call_limit/](model_call_limit/_index.md) - 18 pages
- [model_fallback/](model_fallback/_index.md) - 9 pages
- [model_refusal/](model_refusal/_index.md) - 4 pages
- [model_retry/](model_retry/_index.md) - 15 pages
- [model_router/](model_router/_index.md) - 17 pages
- [pii/](pii/_index.md) - 28 pages
- [provider_tool_search/](provider_tool_search/_index.md) - 7 pages
- [shell_tool/](shell_tool/_index.md) - 33 pages
- [summarization/](summarization/_index.md) - 24 pages
- [todo/](todo/_index.md) - 19 pages
- [tool_call_limit/](tool_call_limit/_index.md) - 20 pages
- [tool_emulator/](tool_emulator/_index.md) - 7 pages
- [tool_error/](tool_error/_index.md) - 9 pages
- [tool_retry/](tool_retry/_index.md) - 15 pages
- [tool_search/](tool_search/_index.md) - 31 pages
- [tool_selection/](tool_selection/_index.md) - 18 pages
- [types/](types/_index.md) - 74 pages

## Files

- [after_agent](after_agent.md) - Logic to run after the agent execution completes.
- [after_model](after_model.md) - Increment tool call counts after a model call and check limits.
- [auto_mode](auto_mode.md) - Tool-risk middleware driven by a decision model.
- [before_agent](before_agent.md) - Classify the latest task and store the complete routing answer.
- [before_model](before_model.md) - Check user messages and tool results for PII before model invocation.
- [configure_trace_policy](configure_trace_policy.md) - Set the process-wide default TracePolicy for agent spans.
- [context_editing](context_editing.md) - Context editing middleware.
- [dynamic_prompt](dynamic_prompt.md) - Decorator used to dynamically generate system prompts for the model.
- [file_search](file_search.md) - File search middleware for Anthropic text editor and memory tools.
- [hook_config](hook_config.md) - Decorator to configure hook behavior in middleware methods.
- [human_in_the_loop](human_in_the_loop.md) - Human in the loop middleware.
- [internal_call_transformer](internal_call_transformer.md) - Tag and filter middleware-internal model calls.
- [model_call_limit](model_call_limit.md) - Call tracking middleware for agents.
- [model_fallback](model_fallback.md) - Model fallback middleware for agents.
- [model_refusal](model_refusal.md) - Opt-in error handling for explicit model refusals.
- [model_retry](model_retry.md) - Model retry middleware for agents.
- [model_router](model_router.md) - Model-routing middleware driven by a decision model.
- [pii](pii.md) - PII detection and handling middleware for agents.
- [provider_tool_search](provider_tool_search.md) - Provider-side tool search middleware.
- [shell_tool](shell_tool.md) - Middleware that exposes a persistent shell tool to agents.
- [summarization](summarization.md) - Summarization middleware.
- [todo](todo.md) - Planning and task management middleware for agents.
- [tool_call_limit](tool_call_limit.md) - Tool call limit middleware for agents.
- [tool_emulator](tool_emulator.md) - Tool emulator middleware for testing.
- [tool_error](tool_error.md) - Tool error middleware for agents.
- [tool_retry](tool_retry.md) - Tool retry middleware for agents.
- [tool_search](tool_search.md) - Client-side tool search: the model searches a catalog and loads what it finds.
- [tool_selection](tool_selection.md) - LLM-based tool selector middleware.
- [types](types.md) - Types for middleware and agents.
- [wrap_model_call](wrap_model_call.md) - Filter tools based on LLM selection before invoking the model via handler.
- [wrap_tool_call](wrap_tool_call.md) - Intercept tool execution and retry on failure.
