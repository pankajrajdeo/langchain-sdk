---
title: "PIIMiddleware"
description: "Detect and handle Personally Identifiable Information (PII) in conversations."
source: "https://reference.langchain.com/python/langchain/agents/middleware/pii/PIIMiddleware"
category: "reference"
tags: [reference, langchain, agents, middleware, pii, piimiddleware]
---

# PIIMiddleware

> **Class** in `langchain`

📖 [View in docs](https://reference.langchain.com/python/langchain/agents/middleware/pii/PIIMiddleware)

Detect and handle Personally Identifiable Information (PII) in conversations.

This middleware detects common PII types and applies configurable strategies
to handle them. It can detect emails, credit cards, IP addresses, MAC addresses, and
URLs in both user input and agent output.

Built-in detectors look for common formats and can miss sensitive values or match
unrelated text. Do not rely on them as the sole safeguard against disclosure.

With `apply_to_input=True`, the middleware checks the text of all user messages
in state before each model call. For messages with multiple content blocks, it
checks each string and each block's `text` field independently. It does not
extract text from PDFs, images, or other binary attachments.

With `strategy="block"`, raising `PIIDetectionError` does not remove the input
from checkpointed state. A clean follow-up still fails while the blocked message
remains in the thread. To continue, use `agent.update_state` to replace it with
a corrected `HumanMessage` with the same ID or remove it with `RemoveMessage`.

Built-in PII types:

- `email`: Email addresses
- `credit_card`: Credit card numbers (validated with Luhn algorithm)
- `ip`: IPv4 and IPv6 addresses (validated with the standard library)
- `mac_address`: MAC addresses
- `url`: URLs (both `http`/`https` and bare URLs)

Strategies:

- `block`: Raise an exception when PII is detected
- `redact`: Replace PII with `[REDACTED_TYPE]` placeholders
- `mask`: Partially mask PII (e.g., `****-****-****-1234` for credit card)
- `hash`: Replace PII with deterministic hash (e.g., `<email_hash:a1b2c3d4>`)

Strategy Selection Guide:

| Strategy | Preserves Identity? | Best For                                |
| -------- | ------------------- | --------------------------------------- |
| `block`  | N/A                 | Reject messages with detected PII       |
| `redact` | No                  | Replace detected PII with placeholders   |
| `mask`   | No                  | Human readability, customer service UIs |
| `hash`   | Yes (pseudonymous)  | Analytics, debugging                    |

Every `PIIMiddleware`, including one that only checks input, wraps the agent's
model and tool calls. As a result:

- A tool-less agent gets a `tools` node.
- A tool-less agent whose model returns a tool call gets an error `ToolMessage` and
    calls the model again instead of ending.
- `create_agent` skips its check for unknown tools added by middleware: instead of a
    `ValueError`, such a tool is offered to the model and calling it gives an error
    `ToolMessage`.
- Traces show `PIIMiddleware[...]` wrapper spans.

## Signature

```python
PIIMiddleware(
    self,
    pii_type: Literal['email', 'credit_card', 'ip', 'mac_address', 'url'] | str,
    *,
    strategy: Literal['block', 'redact', 'mask', 'hash'] = 'redact',
    detector: Callable[[str], list[PIIMatch]] | str | None = None,
    apply_to_input: bool = True,
    apply_to_output: bool = False,
    apply_to_tool_results: bool = False,
)
```

## Description

**Example:**

```python
from langchain.agents.middleware import PIIMiddleware
from langchain.agents import create_agent

# Redact all emails in user input
agent = create_agent(
    "openai:gpt-5.5",
    middleware=[
        PIIMiddleware("email", strategy="redact"),
    ],
)

# Use different strategies for different PII types
agent = create_agent(
    "openai:gpt-5.5",
    middleware=[
        PIIMiddleware("credit_card", strategy="mask"),
        PIIMiddleware("url", strategy="redact"),
        PIIMiddleware("ip", strategy="hash"),
    ],
)

# Custom PII type with regex
agent = create_agent(
    "openai:gpt-5.5",
    middleware=[
        PIIMiddleware("api_key", detector=r"sk-[a-zA-Z0-9]{32}", strategy="block"),
    ],
)
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pii_type` | `Literal['email', 'credit_card', 'ip', 'mac_address', 'url'] \| str` | Yes | Type of PII to detect.  Can be a built-in type (`email`, `credit_card`, `ip`, `mac_address`, `url`) or a custom type name. |
| `strategy` | `Literal['block', 'redact', 'mask', 'hash']` | No | How to handle detected PII.  Options:  * `block`: Raise `PIIDetectionError` when PII is detected * `redact`: Replace with `[REDACTED_TYPE]` placeholders * `mask`: Partially mask PII (show last few characters) * `hash`: Replace with deterministic hash (format: `<type_hash:digest>`) (default: `'redact'`) |
| `detector` | `Callable[[str], list[PIIMatch]] \| str \| None` | No | Custom detector function or regex pattern.  * If `Callable`: Function that takes content string and returns     list of `PIIMatch` objects * If `str`: Regex pattern to match PII * If `None`: Uses built-in detector for the `pii_type` (default: `None`) |
| `apply_to_input` | `bool` | No | Check all user messages in state before each model call. Unchanged inputs are skipped on subsequent calls in the same thread. (default: `True`) |
| `apply_to_output` | `bool` | No | Whether to check AI messages after model call.  The reply is checked before it is written to state or streamed. Model calls made under this middleware, including those of middleware listed after it, are tagged `nostream`, so their tokens are not streamed: the reply arrives as one message. Tool-call arguments and reasoning are not checked and stay as the model wrote them. `astream_events` v1/v2 and tracing still see the raw reply; `stream_events(version="v3")` redacts its own wire. (default: `False`) |
| `apply_to_tool_results` | `bool` | No | Whether to check tool result messages after tool execution.  Each result is checked before it is written to state or streamed, including the `ToolMessage`s in a `Command` or list the tool returns. The tool runs as a copy tagged `nostream`, so its calls do not appear in the `tools` stream mode. The copy is shallow, so an attribute the tool reassigns on itself is not kept and a lazily created private client is rebuilt on every call; a tool that a later middleware swaps in is not tagged. (default: `False`) |

## Extends

- `AgentMiddleware[AgentState[ResponseT], ContextT, ResponseT]`

## Constructors

```python
__init__(
    self,
    pii_type: Literal['email', 'credit_card', 'ip', 'mac_address', 'url'] | str,
    *,
    strategy: Literal['block', 'redact', 'mask', 'hash'] = 'redact',
    detector: Callable[[str], list[PIIMatch]] | str | None = None,
    apply_to_input: bool = True,
    apply_to_output: bool = False,
    apply_to_tool_results: bool = False,
) -> None
```

| Name | Type |
|------|------|
| `pii_type` | `Literal['email', 'credit_card', 'ip', 'mac_address', 'url'] \| str` |
| `strategy` | `Literal['block', 'redact', 'mask', 'hash']` |
| `detector` | `Callable[[str], list[PIIMatch]] \| str \| None` |
| `apply_to_input` | `bool` |
| `apply_to_output` | `bool` |
| `apply_to_tool_results` | `bool` |

## Properties

- `state_schema`
- `apply_to_input`
- `apply_to_output`
- `apply_to_tool_results`
- `pii_type`
- `strategy`
- `detector`
- `transformers`
- `name`

## Methods

- [`before_model()`](https://reference.langchain.com/python/langchain/agents/middleware/pii/PIIMiddleware/before_model)
- [`abefore_model()`](https://reference.langchain.com/python/langchain/agents/middleware/pii/PIIMiddleware/abefore_model)
- [`after_model()`](https://reference.langchain.com/python/langchain/agents/middleware/pii/PIIMiddleware/after_model)
- [`aafter_model()`](https://reference.langchain.com/python/langchain/agents/middleware/pii/PIIMiddleware/aafter_model)
- [`wrap_model_call()`](https://reference.langchain.com/python/langchain/agents/middleware/pii/PIIMiddleware/wrap_model_call)
- [`awrap_model_call()`](https://reference.langchain.com/python/langchain/agents/middleware/pii/PIIMiddleware/awrap_model_call)
- [`wrap_tool_call()`](https://reference.langchain.com/python/langchain/agents/middleware/pii/PIIMiddleware/wrap_tool_call)
- [`awrap_tool_call()`](https://reference.langchain.com/python/langchain/agents/middleware/pii/PIIMiddleware/awrap_tool_call)

---

[View source on GitHub](https://github.com/langchain-ai/langchain/blob/1203fe148d1cfbb3d2d1b98a3b3ea273ca22e17e/libs/langchain_v1/langchain/agents/middleware/pii.py#L567)
