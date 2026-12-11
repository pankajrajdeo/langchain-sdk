---
title: "AgentCoreSandbox integration"
description: "Integrate with the AgentCoreSandbox sandbox backend using LangChain Python."
source: "https://docs.langchain.com/oss/python/integrations/sandboxes/aws"
category: "docs"
tags: [docs, integrations, sandboxes, aws]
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

# AgentCoreSandbox integration

> Integrate with the AgentCoreSandbox sandbox backend using LangChain Python.

[Amazon Bedrock AgentCore Code Interpreter](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/code-interpreter-tool.html) is a sandbox backend for [Deep Agents](https://github.com/langchain-ai/deepagents), enabling secure code execution in isolated MicroVM environments.

## Installation

**pip**

```bash
pip install langchain-agentcore-codeinterpreter
```

**uv**

```bash
uv add langchain-agentcore-codeinterpreter
```

## Create a sandbox backend

See the [sandboxes guide](../../deepagents/sandboxes.md) for usage, file operations, and lifecycle details.

```python
from bedrock_agentcore.tools.code_interpreter_client import CodeInterpreter
from langchain_agentcore_codeinterpreter import AgentCoreSandbox

interpreter = CodeInterpreter(region="us-west-2")
interpreter.start()

backend = AgentCoreSandbox(interpreter=interpreter)
result = backend.execute("echo hello")
print(result.output)

interpreter.stop()
```

## Use with Deep Agents

```python
from bedrock_agentcore.tools.code_interpreter_client import CodeInterpreter
from langchain_agentcore_codeinterpreter import AgentCoreSandbox
from langchain_anthropic import ChatAnthropic

from deepagents import create_deep_agent

interpreter = CodeInterpreter(region="us-west-2")
interpreter.start()

backend = AgentCoreSandbox(interpreter=interpreter)

agent = create_deep_agent(
    model=ChatAnthropic(model="claude-sonnet-4-6"),
    system_prompt="You are a coding assistant with sandbox access.",
    backend=backend,
)

try:
    result = agent.invoke(
        {"messages": [{"role": "user", "content": "Write and run a Python script"}]}
    )
finally:
    interpreter.stop()
```

## Cleanup

Always stop the interpreter when you are done to release resources.

See also: [Sandboxes](../../deepagents/sandboxes.md).

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/sandboxes/aws.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
