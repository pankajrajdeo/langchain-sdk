---
title: "How to define a code evaluator"
description: "Code evaluators in the LangSmith UI allow you to write custom evaluation logic using Python or TypeScript code directly in the interface. Unlike LLM-as-a-judge evaluators that use a model to evaluate..."
source: "https://docs.langchain.com/langsmith/code-evaluator-ui"
category: "docs"
tags: [docs, langsmith, code-evaluator-ui]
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

# How to define a code evaluator

Code evaluators in the [LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-code-evaluator-ui) allow you to write custom evaluation logic using Python or TypeScript code directly in the interface. Unlike [LLM-as-a-judge](llm-as-judge.md) evaluators that use a model to evaluate outputs, code evaluators use deterministic logic you define.

> [!NOTE]
>
> To create a code evaluator that appears in the LangSmith UI programmatically, refer to [Manage evaluators with the SDK](manage-evaluators-sdk.md). To define a code evaluator function that you pass to `evaluate()`, refer to [How to define a code evaluator (SDK)](code-evaluator-sdk.md). To grade outputs against assertions saved on dataset examples, refer to [Use assertions](assertions.md).

## Step 1. Create the evaluator

1. Create an evaluator from one of the following pages in the [LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-code-evaluator-ui):
   * In the Playground or from a dataset: Select the **+ Evaluator** button.
   * Select **Add rules**, configure your rule and select **Apply evaluator**.
2. Under **Create from scratch**, select **Code Evaluator**. In the Playground, select **Custom code** under **Code evaluator** instead. The **Configure Evaluator** pane opens.
3. Give your evaluator a clear name that describes what it measures (e.g., "Exact Match").

## Step 2. Write your evaluator code

> [!NOTE]
>
> Where Sandboxes are available, new Python and JavaScript code evaluators you create in the LangSmith UI are [advanced code evaluators](advanced-code-evaluators.md). They can install public packages, make network requests, and authenticate with workspace secrets.
>
> Code evaluators without advanced features have the following restrictions. These include evaluators created before advanced features became the default, and evaluators on deployments without Sandboxes.
>
> **Allowed Libraries**: You can import all standard library functions, as well as the following public packages (versions are provided by the bundled Pyodide release):
>
```
> numpy
> pandas
> jsonschema
> scipy
> scikit-learn
> pyyaml (import as yaml)
```
>
> **Network Access**: You cannot access the internet from a code evaluator without advanced features.

In the **Configure Evaluator** pane, define your evaluation logic using Python or TypeScript.

Your evaluator function must be named `perform_eval` and should:

1. Accept `run` and `example` parameters.
2. Access data via `run['inputs']`, `run['outputs']`, and `example['outputs']`.
3. Return a dictionary where each key is a metric name and each value is the score for that metric. Each key represents a piece of feedback you want to return. For example, `{"correctness": 1, "silliness": 0}` would create two pieces of feedback on the run.

> [!NOTE]
>
> LangSmith passes a dataset example as a second argument when you test the evaluator against a dataset sample and when the evaluator scores an experiment run. Otherwise, it passes only the run. To handle both cases in Python, define the function as `perform_eval(run, example=None)`. In a code evaluator without advanced features, a function that accepts only `run` fails with `TypeError: perform_eval() takes 1 positional argument but 2 were given`.

### Function signature

```python
def perform_eval(run, example):
    # Access the data
    inputs = run['inputs']
    outputs = run['outputs']
    reference_outputs = example['outputs']  # Optional: reference/expected outputs

    # Your evaluation logic here
    score = ...

    # Return a dict with your metric name
    return {"metric_name": score}
```

### Example: Exact match evaluator

```python
def perform_eval(run, example):
    """Check if the answer exactly matches the expected answer."""
    actual = run['outputs']['answer']
    expected = example['outputs']['answer']

    is_correct = actual == expected
    return {"exact_match": is_correct}
```

### Example: Input-based evaluator

```python
def perform_eval(run, example):
    """Check if the input text contains toxic language."""
    text = run['inputs'].get('text', '').lower()
    toxic_words = ["idiot", "stupid", "hate", "awful"]

    is_toxic = any(word in text for word in toxic_words)
    return {"is_toxic": is_toxic}
```

## Step 3. Save and test

1. Save your evaluator. For advanced code evaluators, saving starts a [build](advanced-code-evaluators.md#build-and-test-the-evaluator).
2. Click **Test** to try your evaluator on sample data. For an advanced code evaluator, wait for the build to finish first.

## Use your code evaluator

Once created, you can use your code evaluator:

* When running evaluations from the [Playground](prompt-engineering-concepts.md#playground)
* As part of a dataset to [automatically run evaluations on experiments](bind-evaluator-to-dataset.md)

## Related

* [LLM-as-a-judge evaluator (UI)](llm-as-judge.md): Use an LLM to evaluate outputs
* [Composite evaluators](composite-evaluators-ui.md): Combine multiple evaluator scores

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/code-evaluator-ui.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
