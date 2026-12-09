---
title: "input_message_id"
description: "The id a run's input message gets when it has none."
source: "https://reference.langchain.com/python/langgraph/pregel/_messages/input_message_id"
category: "reference"
tags: [reference, langgraph, pregel, messages, input_message_id]
---

# input_message_id

> **Function** in `langgraph`

📖 [View in docs](https://reference.langchain.com/python/langgraph/pregel/_messages/input_message_id)

The id a run's input message gets when it has none.

`run_id` is the run's `configurable["run_id"]`, a UUID; any other string
raises `ValueError`. `key` is the channel the message is written to and
`index` its position in the list written there, 0 when it is written
alone. The id can be found from the run alone, without reading its
checkpoints, so servers store and look it up: the
`uuid5(run_id, "input:{key}:{index}")` form will not change.

Each run on a thread needs its own run id. A run that reuses an earlier
run's id would give its input that run's ids; a message whose id is
already on the thread gets a random id instead, with a warning.

## Signature

```python
input_message_id(
    run_id: str | UUID,
    key: str,
    index: int,
) -> str
```

---

[View source on GitHub](https://github.com/langchain-ai/langgraph/blob/07eb85e580a8cb5611dd9a87672a84a9bb6cb39d/libs/langgraph/langgraph/pregel/_messages.py#L728)
