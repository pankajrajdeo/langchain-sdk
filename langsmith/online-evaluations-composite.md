---
title: "Set up composite online evaluators"
description: "Online evaluations provide real-time feedback on your production traces. This is useful to continuously monitor the performance of your application: to identify issues, measure improvements, and..."
source: "https://docs.langchain.com/langsmith/online-evaluations-composite"
category: "docs"
tags: [docs, langsmith, online-evaluations-composite]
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

# Set up composite online evaluators

[Online evaluations](evaluation-concepts.md#online-evaluations) provide real-time feedback on your production [traces](observability-concepts.md#traces). This is useful to continuously monitor the performance of your application: to identify issues, measure improvements, and ensure consistent quality over time.

[**Composite evaluators**](composite-evaluators-ui.md) are a way to combine multiple evaluator scores into a single [score](evaluation-concepts.md#evaluator-outputs). This is useful when you want to evaluate multiple aspects of your application and combine the results into a single result.

> [!NOTE]
>
> Online evaluators extend trace retention by default. You can [opt out for an individual evaluator](evaluators.md#manage-evaluator-trace-retention) when the agent environment uses base retention. Other actions can still extend those traces. If [extended retention is disabled for the organization or the workspace](data-purging-compliance.md#disable-extended-trace-retention), evaluations continue without new retention upgrades, regardless of saved environment defaults.

## View online evaluators

Select your agent, go to **Tracing**, and select the environment. To view existing online evaluators for that environment, click the **Online Evaluators** tab.

## Configure composite online evaluators

You can create composite evaluators on an [agent environment](agent-environments.md) for [online evaluations](evaluation-concepts.md#online-evaluations). With composite evaluators in the UI, you can compute a weighted average or weighted sum of multiple evaluator scores, with configurable weights.

### 1. Navigate to the agent environment

To start configuring a composite evaluator, select your agent, go to **Tracing**, and select the environment.

From the agent environment view, navigate to the **Online Evaluators** tab. Click **+ Evaluator** to open the **Add Evaluator** panel. Click **Composite Score** under **Create from scratch**.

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

Composite scores are attached to a run as **feedback**, similarly to feedback from a single evaluator.

**On an agent environment**:

* Composite scores appear as feedback on runs.
* [Filter for runs](filter-traces.md) with a composite score, or where the composite score meets a certain threshold.
* [Create a chart](dashboards.md#custom-dashboards) to visualize trends in the composite score over time.

> [!NOTE]
>
> If any of the constituent evaluators are not configured on the run, the composite score will not be calculated for that run.

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/online-evaluations-composite.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
