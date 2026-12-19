---
title: "LangSmith Engine"
description: "LangSmith Engine is the agent for agent engineering, turning production traces into recommendations, fixes, and datasets across the development lifecycle."
source: "https://docs.langchain.com/langsmith/engine"
category: "docs"
tags: [docs, langsmith, engine]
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

# LangSmith Engine

> LangSmith Engine is the agent for agent engineering, turning production traces into recommendations, fixes, and datasets across the development lifecycle.

LangSmith Engine is the LangSmith agent for agent engineering. Working from your production traces, it makes recommendations to fix issues or optimize your agent, each with a diagnosis and a proposed fix, so you can ship more reliable agents without searching through traces by hand. Set [goals](engine-goals.md) to focus Engine on the outcomes you care about, such as cost or answer quality, and to track whether Engine's changes improve each outcome. To start, [set up Engine](engine-setup.md) for an [agent environment](agent-environments.md).

## Engine across the lifecycle

For each recommendation, Engine surfaces the contributing traces, proposes a fix, keeps the recommendation current by attaching new traces that show the same pattern, and creates ground truth dataset examples from the production trace inputs.

> [card] [Build: Open a pull request](engine-recommendations.md#open-a-pull-request)
>
> Apply the proposed fix by opening a pull request in your connected repository. Engine can propose code changes for an agent built with any framework or SDK.

> [card] [Test: Generate datasets](engine-recommendations.md#add-offline-examples)
>
> Create ground truth dataset examples from production traces for offline evaluation, so you can verify a fix before it ships.

> [card] [Monitor: Track recommendations](engine-recommendations.md#filter-and-sort-recommendations)
>
> Surface and prioritize recommendations from your traces, and attach each new matching trace to its recommendation.

## How Engine differs from Insights

Engine and [Insights](insights.md) both analyze your traces, but they answer different questions:

* **Insights** is an analytics tool. Insights groups traces into categories, either generated automatically or defined by you. It reports metrics for each category so you can see how usage patterns change over time.
* **Engine** recommends specific changes to your agent. Each recommendation it makes comes with a diagnosis, the traces that support it, and a proposed fix.

Use Insights to understand how people use your agent. Use Engine to find out how to improve your agent.

## How Engine works

Engine helps you improve your agent against the [goals](engine-goals.md) you define, such as lowering cost per conversation or improving answer quality. It scans each connected agent environment on a dynamic schedule tuned to balance cost and performance. For each goal, Engine compares the traces that score best and worst on the goal's metric and files its recommendations under the goal. It also clusters its other findings into recommendations and prioritizes them by severity.

### The recommendation lifecycle

Each recommendation moves through a closed loop in which Engine:

1. Detects a recurring pattern in your traces.
2. Diagnoses the root cause against your traces and connected source code.
3. Proposes a fix as a pull request.
4. Tracks the recommendation over time, automatically adding new traces that match the same pattern, and generates ground truth [dataset examples](manage-datasets.md) so you can verify a fix. See [Review recommendations](engine-recommendations.md).
5. Reopens the recommendation automatically if it resurfaces after being closed.

```mermaid
flowchart LR
    detect["Detect recurring pattern"]:::trigger --> diagnose["Diagnose root cause"]:::process
    diagnose --> fix["Propose fix as PR"]:::process
    fix --> prevent["Track matching traces and generate dataset examples"]:::output
    prevent --> close["Close recommendation"]:::decision
    close -->|"resurfaces"| detect

    classDef trigger fill:#F6FFDB,stroke:#6E8900,stroke-width:2px,color:#2E3900
    classDef process fill:#E5F4FF,stroke:#006DDD,stroke-width:2px,color:#030710
    classDef output fill:#EBD0F0,stroke:#885270,stroke-width:2px,color:#441E33
    classDef decision fill:#FDF3FF,stroke:#7E65AE,stroke-width:2px,color:#504B5F
```

<a id="notify-a-slack-channel"></a>

### How Engine selects traces

Engine draws on several signals to decide which traces to review. It looks for traces that raise errors, traces that behave unusually, and problems in traces that look normal, such as a wrong answer that raises no error. It also uses other curated signals.

Trace feedback is another signal Engine uses. It includes scores from online evaluators and annotation queues, ratings from your users, and traces you [flag for Engine](engine-recommendations.md#flag-a-trace-for-engine). Feedback added after a trace ran still counts, such as a score a reviewer leaves in an annotation queue a week later.

Engine uses trace feedback from any source automatically, so you do not need to set anything up.

A recommendation based on trace feedback lists that feedback, so you can see which scores or ratings Engine acted on. For more information, see [Review evidence](engine-recommendations.md#review-evidence).

### How Engine learns from your actions on recommendations

Engine gets more accurate as you work through recommendations. On each scheduled scan, Engine turns every action you took on recommendations since the last scan into a general rule in the **User Preferences** section of the environment's [agent overview](engine-setup.md#give-context-on-your-agent). Later scans use those rules to decide what to recommend and at what priority.

Engine learns from these actions, including any reason you give with them:

* **Closing a recommendation** or marking it **Incorrectly Flagged**: Engine treats that kind of recommendation as lower priority.
* **Changing a recommendation's severity**: Engine records how much that category matters for your agent.
* **Opening a pull request**: Engine records that the category is real and worth a proposed fix.

For example, suppose your agent processes payments, and Engine flags a trace that contains a full credit card number as unredacted personally identifiable information (PII). Your agent handles card numbers by design, so you mark the recommendation **Incorrectly Flagged** with the reason "This agent processes card numbers as part of checkout." Engine records that card numbers in the payment flow are expected. If you keep dismissing recommendations in the same category, Engine lowers that category's severity one level at a time. It does not go below low, so the pattern stays visible without crowding out urgent recommendations.

Engine does not learn from changes that come from automation, such as a pull request merging, or from actions you [ask Engine to take](ask-engine.md#engine). To review or correct what Engine has learned, edit the **User Preferences** section of the agent overview.

## Why connect a repository

Connecting a GitHub repository or GitLab project is optional, but Engine makes more recommendations, and more useful ones, when it can read your source code. With source access, Engine locates the code path behind the traces it analyzes and grounds its diagnosis and proposed fix in your actual implementation. That holds even if you never merge an Engine pull request: you can apply the fix yourself or copy the fix context into your coding assistant.

On GitHub, Engine's access comes from the GitHub App and is limited to two actions:

* **Read** the repositories you select when you install the app.
* **Open pull requests** from fix branches it creates.

On GitLab, Engine acts as the account whose access token a workspace admin connects, usually a dedicated service account. Engine reads the projects that account belongs to, pushes fix branches, and opens merge requests, within the permissions of the account's role.

Engine never merges a pull or merge request. Every change it proposes goes through your review and branch protection rules. You can revoke access at any time by uninstalling the GitHub App or disconnecting GitLab. For token lifetimes, sandboxing, and retention, see the [GitHub](engine-security.md#github-integration) and [GitLab](engine-security.md#gitlab-integration) sections of Engine security. To connect a repository, see [Connect Engine to your repository](engine-repositories.md).

## Manage Engine costs

### Understand LSU costs

> [!NOTE]
>
> LangSmith Cloud uses LangChain-managed inference. Self-hosted deployments can also use [their own model providers](engine-self-hosted-model-providers.md), with API keys or cloud identity. [BYOC](engine-byoc.md) deployments use only their own model providers. With your own providers, you pay them for model calls and LangChain charges a lower LSU rate for Engine usage.

Engine charges in **LangChain Standard Units (LSUs)**, a normalized unit of work covering compute, storage, and memory, plus model inference when LangChain provides it. LSU consumption scales with the number of traces analyzed, the number and complexity of the LLM calls Engine makes to build its recommendations, and the size of any connected repository. For the LSU price, see [LangSmith pricing](https://www.langchain.com/pricing). For an estimate of your expected LSU usage, see the [LangSmith Usage Calculator](https://www.langchain.com/pricing#pricing-calc).

On initialization, Engine audits past traces, clusters and prioritizes recommendations by severity, and proposes fixes to your prompts or code (if a repository is connected). Recurring scans run on a dynamic schedule tuned to balance cost and performance, whether or not they find anything new, and surface new recommendations.

### Set the analysis level

The analysis level controls how many of an agent environment's traces Engine analyzes, and so how many LSUs it uses. [Setup](engine-setup.md#turn-on-engine-for-an-agent-environment) starts Engine at **Standard**. Change it under **Analysis level** in the [**Engine settings**](engine-setup.md#configure-engine) panel:

* **Reduced**: Monitors fewer traces at a lower cost.
* **Standard** (default): Analyzes more of your eligible traces for fuller coverage.
* **Expanded**: Maximum coverage for high-volume environments. Available only for environments with enough tracing volume.

The **Engine settings** panel shows an estimated monthly cost range that updates with the level you choose.

### Set spend limits and monitor usage

Organization Admins can set spend limits at two levels:

* **Org-wide limit**: Open **Settings** and select **Engine** under **Engine**. On the month-to-date spend card, click the limit chip and set a limit in the popover.
* **Agent environment limit**: Select your agent and go to **Engine**. Select the environment from the environment switcher at the top of the page, then click the **Configure Engine**  icon. Under **Spend limit**, click the limit chip (the chip reads **None** when no limit is set) and set a limit in the popover.

You can enter limits in LSU or USD. When a limit is reached, LangSmith pauses new Engine runs until the limit is raised or the next monthly billing period begins.

The two levels default differently:

* **Org-wide limit**: Choose **Default**, **No limit**, or a custom cap. Until an admin chooses, the default applies (750 LSU per month), so Engine spend is capped even though no one has set a limit. The **Engine** settings page names the enforced limit and its source.
* **Agent environment limit**: Leave the popover's field blank for no limit. Use **Remove limit** to clear a cap you set earlier.

To stop Engine for an agent environment or for the whole organization, see [Pause Engine or delete its recommendations](engine-setup.md#pause-engine-or-delete-its-recommendations).

To monitor usage, you can view your organization's monthly LSU spend on the **Engine** page in **Settings**, or view the spend for an agent environment in its [**Engine settings**](engine-setup.md#configure-engine) panel.

For offline self-hosted deployments, spend reporting and limit enforcement differ. See [Air-gapped installations](engine-self-hosted.md#air-gapped-installations).

## Get started

> [card] [Set up Engine](engine-setup.md)
>
> Enable Engine for your organization and turn it on for an agent environment.

> [card] [Set goals](engine-goals.md)
>
> Tell Engine what to improve, measure it from your traces, and track progress. LangSmith Cloud only.

> [card] [Review recommendations](engine-recommendations.md)
>
> Review the recommendations Engine makes, open pull requests, and create dataset examples.

> [card] [Connect Engine to your repository](engine-repositories.md)
>
> Let Engine read your source code and open pull requests with proposed fixes.

## See also

* [Chat with Engine](ask-engine.md): Investigate traces and create datasets in LangSmith or Slack, and schedule checks in Slack.
* [Engine notifications](engine-notifications.md): Send recommendations to Slack, Jira, or your incident-management and paging tools.
* [Validate fixes automatically](engine-fix-validation.md): Replay a recommendation's traces before and after Engine's fix to confirm that the fix works (beta, LangSmith Cloud only).
* [Probe your agent with Red Teaming](engine-red-teaming.md): Probe a deployed agent with synthetic requests before failures reach production (beta, LangSmith Cloud only).
* [Engine security](engine-security.md): How Engine handles your data, and its GitHub and model subprocessor controls.
* [Engine on self-hosted LangSmith](engine-self-hosted.md): Install and run Engine on your LangSmith instance.
* [Engine on BYOC](engine-byoc.md): Set up Engine on your data plane.

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/engine.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
