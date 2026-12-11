---
title: "How to retry failed runs in experiments (Python only)"
description: "When running evaluations on large datasets, you may encounter failures on a small subset of examples due to rate limits, network issues, or other transient errors. Rather than re-running the entire..."
source: "https://docs.langchain.com/langsmith/evaluate-with-retry"
category: "docs"
tags: [docs, langsmith, evaluate-with-retry]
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

# How to retry failed runs in experiments (Python only)

When running [evaluations](evaluation-concepts.md#evaluation-lifecycle) on large [datasets](evaluation-concepts.md#datasets), you may encounter failures on a small subset of examples due to rate limits, network issues, or other transient errors. Rather than re-running the entire evaluation, you can identify and retry only the failed examples on an [experiment](evaluation-concepts.md#experiment).

This guide shows an approach to build retry logic into your evaluation workflow and to retry only the failed examples. You can use the `error_handling='ignore'` parameter to skip logging errored runs, then automatically identify unsuccessful examples and re-run them in Python.

## Step 1. Run the initial evaluation

Run the initial evaluation, ignoring errors to  prevent errored runs from being logged:

```python
from langsmith import Client

client = Client()

# Run initial evaluation, ignoring errors
# error_handling='ignore' prevents errored runs from being logged
results = await client.aevaluate(
    target,
    data="dataset",
    evaluators=[your_evaluators],
    error_handling='ignore'
)
```

## Step 2. Retry on failed examples and log to same experiment

Fetch all the unsuccessful examples:

```python
# Identify unsuccessful examples
experiment = client.read_project(project_name=results.experiment_name)
successful_example_ids = {
    run.reference_example_id
    async for run in client.runs.query(
        project_ids=[str(experiment.id)],
        min_start_time=experiment.start_time,
        is_root=True,
        has_error=False,
        selects=["REFERENCE_EXAMPLE_ID"],
    )
}
unsuccessful_examples = [
    e for e in client.list_examples(dataset_name="dataset") if str(e.id) not in successful_example_ids
]
```

Next, re-run all the failed examples and log them to the same experiment:

```python
# Retry only the failed examples, log
results_retry = await client.aevaluate(
    target,
    unsuccessful_examples,
    evaluators=[your_evaluators],
    experiment=results.experiment_name,
    error_handling='ignore'
)
```

## Related topics

* [Run an evaluation](evaluate-llm-application.md)
* [Run an evaluation asynchronously](evaluation-async.md)
* [Handle model rate limits](handle-model-rate-limiting.md)
* [Experiment configuration](experiment-configuration.md)
* [Evaluate existing experiment](evaluate-existing-experiment.md)

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/evaluate-with-retry.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
