---
title: "Use assertions"
description: "Review and edit the assertions LangSmith Engine proposes from a recommendation's traces, then save them as dataset examples for offline evaluation."
source: "https://docs.langchain.com/langsmith/assertions"
category: "docs"
tags: [docs, langsmith, assertions]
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

# Use assertions

> Review and edit the assertions LangSmith Engine proposes from a recommendation's traces, then save them as dataset examples for offline evaluation.

Assertions turn English-language standards into an automated check. They are short, free-form claims about what a correct answer should or should not include. [LangSmith Engine](engine.md) proposes assertions for the traces behind a [recommendation](engine-recommendations.md). You review and edit them in a [single-run annotation queue](annotation-queues.md#single-run-annotation-queues), and LangSmith saves them on a [dataset example](example-data-format.md). Any [offline evaluator](evaluation-concepts.md#offline-evaluations) can then check whether new outputs from your application satisfy each claim.

When a run's output is wrong, assertions let you describe a correct answer instead of writing one by hand.

> [!NOTE]
>
> The **Assertions** section appears only on run items that LangSmith Engine proposed as offline examples. It does not appear on other runs, on [thread](observability-concepts.md#threads) items, or in [pairwise queues](annotation-queues.md#pairwise-annotation-queues). Assertions are available in the LangSmith UI only.

## Review proposed assertions

To review and save the assertions Engine proposes:

1. On an Engine recommendation, click **Engine proposed N examples**, then click **Edit in annotation queue**. For details, see [Add offline examples](engine-recommendations.md#add-offline-examples).

2. In the annotation queue, find the **Assertions** section in the side panel. Engine fills it with its proposed assertions, and the run shows a **Proposed by Engine** banner.

3. Edit each assertion's **key**, a short summary of the claim (for example, `must_cite_source` or `must_not_invent_url`), and its one-sentence **comment** describing the claim.

   The key is free-form. The `must_` and `must_not_` prefixes are a naming convention. LangSmith does not treat them specially.

4. (Optional) Click **+ Add** to add an assertion, or click the delete icon on a row to remove it.

   While the run has assertions, LangSmith replaces the run's outputs with a read-only preview of the assertions, labeled as reference outputs. This preview is what gets saved to the dataset. The run's actual output is not saved, because assertions describe what a correct answer should include, not what this run produced.

   To edit the run's **Inputs** before you save the example, such as to refine the prompt, enable [**Classic Trace View**](annotation-queues.md#data-formatting) for the queue. The outputs stay locked to the assertion preview while any assertions remain.

5. Click **Add to Dataset & Next** in the side panel footer (keyboard shortcut: <kbd>⌘ Enter</kbd> on macOS or <kbd>Ctrl Enter</kbd> elsewhere). LangSmith adds the current run to the queue's [default dataset](annotation-queues.md#basic-details), or prompts you to pick one if no default is configured. The queue then moves you to the next run.

The saved example's `outputs` field is stored as JSON. For example:

```json
{
  "assertions": [
    {
      "key": "must_cite_source",
      "comment": "The response cites the source URL it is drawing from."
    },
    {
      "key": "must_not_invent_url",
      "comment": "The response does not include URLs that do not appear in the inputs."
    }
  ]
}
```

The example's `inputs` field stores the run's inputs, or your edited version if you changed them. See [Example data format](example-data-format.md) for the full shape of a saved example.

## Evaluate against assertions

Write an [offline evaluator](evaluation-concepts.md#offline-evaluations) that reads the saved assertions from `reference_outputs["assertions"]` and returns one feedback score per assertion. The minimal shape:

```python
def grade_against_assertions(outputs: dict, reference_outputs: dict) -> list[dict]:
    """Return one feedback score per assertion."""
    feedback = []
    for assertion in reference_outputs["assertions"]:
        # Replace with your scoring logic: LLM judge, regex, schema check, and so on.
        score = ...
        feedback.append({"key": assertion["key"], "score": score})
    return feedback
```

How you score each claim is up to you. Three patterns are common and can be combined in a single evaluator:

* **[LLM-as-a-judge](llm-as-judge.md)**: For each assertion, prompt a model with the application's output and the assertion's `comment`, and have it return a score. Best when claims are subjective or hard to verify mechanically.
* **[Code-based checks](code-evaluator-ui.md)**: For each assertion, run a deterministic check keyed off the assertion's `key`, such as a regex match, schema validation, or substring presence. Best when the claim has a crisp, mechanical answer.
* **[Partial-credit scoring](multiple-scores.md)**: Return a numeric score (for example, between 0.0 and 1.0) instead of a boolean to grade on a scale and give "partial credit" to outputs that fulfill some, but not all, claims.

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/assertions.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
