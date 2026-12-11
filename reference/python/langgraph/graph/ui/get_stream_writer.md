---
title: "get_stream_writer"
description: "Access LangGraph [StreamWriter][langgraph.types.StreamWriter] from inside a graph node or entrypoint task at runtime."
source: "https://reference.langchain.com/python/langgraph/graph/ui/get_stream_writer"
category: "reference"
tags: [reference, langgraph, graph, ui, get_stream_writer]
---

# get_stream_writer

> **Function** in `langgraph`

📖 [View in docs](https://reference.langchain.com/python/langgraph/config/get_stream_writer)

Access LangGraph [`StreamWriter`][langgraph.types.StreamWriter] from inside a graph node or entrypoint task at runtime.

Can be called from inside any [`StateGraph`][langgraph.graph.StateGraph] node or
functional API [`task`][langgraph.func.task].

## Signature

```python
get_stream_writer() -> StreamWriter
```

## Description

**Using with `StateGraph`:**

```python
from typing_extensions import TypedDict
from langgraph.graph import StateGraph, START
from langgraph.config import get_stream_writer

class State(TypedDict):
    foo: int

def my_node(state: State):
    my_stream_writer = get_stream_writer()
    my_stream_writer({"custom_data": "Hello!"})
    return {"foo": state["foo"] + 1}

graph = (
    StateGraph(State)
    .add_node(my_node)
    .add_edge(START, "my_node")
    .compile(store=store)
)

for chunk in graph.stream({"foo": 1}, stream_mode="custom"):
    print(chunk)
```

```pycon
{"custom_data": "Hello!"}
```

**Using with functional API:**

```python
from langgraph.func import entrypoint, task
from langgraph.config import get_stream_writer

@task
def my_task(value: int):
    my_stream_writer = get_stream_writer()
    my_stream_writer({"custom_data": "Hello!"})
    return value + 1

@entrypoint(store=store)
def workflow(value: int):
    return my_task(value).result()

for chunk in workflow.stream(1, stream_mode="custom"):
    print(chunk)
```

```pycon
{"custom_data": "Hello!"}
```

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/7c7d5cb3ea9da0a83685cc9be6e73799470afe1c/libs/langgraph/langgraph/config.py#L110)
