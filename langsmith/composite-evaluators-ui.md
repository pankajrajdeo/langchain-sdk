---
title: "How to create a composite evaluator"
description: "Composite evaluators are a way to combine multiple evaluator scores into a single score. This is useful when you want to evaluate multiple aspects of your application and combine the results into a..."
source: "https://docs.langchain.com/langsmith/composite-evaluators-ui"
category: "docs"
tags: [docs, langsmith, composite-evaluators-ui]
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

# How to create a composite evaluator

*Composite evaluators* are a way to combine multiple evaluator scores into a single [score](evaluation-concepts.md#evaluator-outputs). This is useful when you want to evaluate multiple aspects of your application and combine the results into a single result.

This guide shows you how to define a [composite evaluator](evaluation-concepts.md#llm-as-judge) using the [LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-composite-evaluators-ui).

> [!NOTE]
>
> To create composite evaluators programmatically using the SDK, refer to [How to create a composite evaluator (SDK)](composite-evaluators-sdk.md).

## Create a composite evaluator

You can create composite evaluators on an [agent environment](agent-environments.md) (for [online evaluations](evaluation-concepts.md#online-evaluations)) or a [dataset](evaluation-concepts.md#datasets) (for [offline evaluations](evaluation-concepts.md#offline-evaluations)). With composite evaluators in the UI, you can compute a weighted average or weighted sum of multiple evaluator scores, with configurable weights.

![LangSmith UI showing an LLM call trace called ChatOpenAI with a system and human input followed by an AI Output.](https://mintcdn.com/langchain-5e9cc07a/cRRwi1N4-QohYC73/langsmith/images/create_composite_evaluator-light.png?fit=max\&auto=format\&n=cRRwi1N4-QohYC73\&q=85\&s=b3859ada8b576ebeaf5399ff15359b10)

### 1. Navigate to the agent environment or dataset

Start from an agent environment or a dataset:

* **Agent environment**: Select your agent, go to **Tracing**, and select the environment. Then select **+ New** > **Add Evaluator** > **Composite score**.
* **Dataset**: Go to **Datasets & Experiments** and select the dataset. Then select **+ Evaluator** > **Composite score**.

### 2. Configure the composite evaluator

1. Name your evaluator.
2. Select an aggregation method, either **Average** or **Sum**.
   * **Average**: ∑(weight\*score) / ∑(weight).
   * **Sum**: ∑(weight\*score).
3. Add the feedback keys you want to include in the composite score.
4. Add the weights for the feedback keys. By default, the weights are equal for each feedback key. Adjust the weights to increase or decrease the importance of specific feedback keys in the final score.
5. Click **Create** to save the evaluator.

> [!TIP]
>
> If you need to adjust the weights for the composite scores, they can be updated after the evaluator is created. The resulting scores will be updated for all runs that have the evaluator configured.

### 3. View composite evaluator results

Composite scores are attached to a run as **feedback**, similarly to feedback from a single evaluator. How you can view them depends on where the evaluation was run:

**On an agent environment**:

* Composite scores appear as feedback on runs.
* [Filter for runs](filter-traces.md) with a composite score, or where the composite score meets a certain threshold.
* [Create a chart](dashboards.md#custom-dashboards) to visualize trends in the composite score over time.

**On a dataset**:

* View the composite scores in the experiments tab. You can also filter and sort experiments based on the average composite score of their runs.
* Click into an experiment to view the composite score for each run.

> [!NOTE]
>
> If any of the constituent evaluators are not configured on the run, the composite score will not be calculated for that run.

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/composite-evaluators-ui.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
