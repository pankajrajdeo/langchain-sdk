---
title: "View usage"
description: "What usage data is available in LangSmith, what each metric means, and what differs for Self-hosted."
source: "https://docs.langchain.com/langsmith/view-usage"
category: "docs"
tags: [docs, langsmith, view-usage]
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

# View usage

> What usage data is available in LangSmith, what each metric means, and what differs for Self-hosted.

LangSmith provides several views into your [organization's](administration-overview.md) usage, depending on your [plan](https://docs.langchain.com/langsmith/pricing-plans.md) and [hosting type](platform-setup.md). This page explains what data is available, what each metric means, and what limitations apply to [Self-hosted](self-hosted.md).

## Usage views

| View | Where to find it | Who can see it | Plan availability |
| - | - | - | - |
| [Usage graph](#usage-graph) | Settings > Organization > Usage Dashboard > Monthly Usage | All org members | All plans |
| [Granular usage](#granular-usage) | Settings > Organization > Usage Dashboard > Granular Usage | All org members | All plans |
| [Contract usage](#contract-usage) | Settings > Organization > Contract Usage (Enterprise) or Credit Usage (self-serve) | Members with `organization:billing:read` (Organization Admin and Operator by default) | Enterprise, and self-serve Cloud with prepaid Gateway Credits |
| [Invoices](#invoices) | Settings > Organization > Invoices | All org members | Self-serve Cloud only |
| [Evaluator spend](evaluator-spend.md) | Evaluators page, evaluator detail | All workspace members | Tracked weekly, resetting at Monday 12AM UTC, separate from the monthly billing period below |
| [LLM Gateway spend](llm-gateway-monitoring.md) | LLM Gateway > Usage | Workspace members with `runs:read-stats` and `projects:read` | Plus and Enterprise |

## Usage graph

The usage graph shows aggregate trace consumption for your [organization](administration-overview.md#organizations), broken down by [workspace](administration-overview.md#workspaces). It covers the current billing period and does not show spend—for spend, refer to the invoice.

Navigate to **Settings** > **Organization** > **Usage Dashboard**, and select the **Monthly Usage** tab.

### Billable metrics

| Metric | What it counts |
| - | - |
| **LangSmith Traces (Base Charge)** | Every trace sent to LangSmith during the billing period, regardless of data retention tier. |
| **LangSmith Traces (Extended Data Retention Upgrades)** | Traces upgraded to [extended retention](usage-and-billing.md#retention-periods). These are charged in addition to the base charge. |
| **LangSmith Deployment Runs** | End-to-end invocations of deployed LangGraph agents. See [LangSmith Agent Server billing](billing.md#langsmith-deployment-billing) for pricing details. |
| **LangSmith Fleet Runs** | End-to-end invocations of [Fleet](fleet.md) agents. Tracked separately for Cloud-hosted and Self-hosted deployments. |
| **LangSmith Deployment Nodes Executed** | Individual LangGraph node executions across deployed agents. Each step in a deployed agent's graph counts as one node execution. Tracked separately for Cloud-hosted and Self-hosted deployments. |

For more details on trace retention tiers, refer to [Data retention](usage-and-billing.md#data-retention).

> [!NOTE]
>
> The usage graph uses the term `tenant_id` interchangeably with workspace ID.

## Contract usage

Contract usage shows how much of a prepaid commitment your organization has consumed. Enterprise organizations see it as **Contract Usage**. Self-serve Cloud organizations that bought prepaid [Gateway Credits](llm-gateway-credits.md) see the same view as **Credit Usage**.

Navigate to **Settings** > **Organization** > **Contract Usage** on Enterprise, or **Settings** > **Organization** > **Credit Usage** on self-serve plans.

This view shows:

* **Usage summary**: Total usage, total credits, and any overages. Overages occur when usage exceeds your total prepaid commitment.
* **Commitment progress bars**: Visual indicators for each commitment showing percentage consumed and dollar amounts for used vs. remaining. Contracts can have multiple commitments that apply to different time periods (e.g., year 1 and year 2 of a multi-year contract) or different products.
* **Monthly usage chart**: Bar chart showing usage amounts for each month within your contract period.
* **Product rates**: Table of your entitled products and their pricing.

> [!NOTE]
>
> Contract usage requires the [`organization:billing:read` permission](organization-workspace-operations.md). It appears only for organizations with an Enterprise contract or prepaid Gateway Credits.

> [!NOTE]
>
> If your contract spans multiple organizations under the same billing entity, the contract usage view shows the **combined** usage accrued across all of those organizations, not just the one you're currently viewing. [Granular usage](#granular-usage) is always scoped to a single organization, so to view granular usage for a specific org, switch to that org and view its granular usage separately.

> [!NOTE]
>
> Self-hosted instances fetch this view's data from `beacon.langchain.com`. For the request and the fields returned, refer to [Contract usage](self-host-egress.md#contract-usage) on the egress page.

## Invoices

Invoices are available on **self-serve Cloud plans only**. Enterprise Cloud organizations have a separate usage view for tracking spend.

Navigate to **Settings** > **Organization** > **Invoices** to see how your usage translates to spend. The first invoice shown is a draft of your current month's invoice, reflecting your running spend to date.

## Granular usage

Granular usage gives trace counts broken down by a dimension you choose (workspace, project, user, or API key) over a time range you select. This is useful for tasks such as charging back trace usage, identifying high-usage users, or auditing trace activity.

> [!NOTE]
>
> Granular usage attributes trace counts, which determine your LangSmith trace charges. It does not attribute model spend. To charge back model spend for requests routed through the LLM Gateway, see [Attribute spend for chargebacks](llm-gateway-monitoring.md#attribute-spend-for-chargebacks). For model costs recorded on other traces, see [Cost tracking](cost-tracking.md).

Navigate to **Settings** > **Organization** > **Usage Dashboard**, and select the **Granular Usage** tab, or use the [granular usage API](granular-usage.md).

### What "traces" means here

The granular usage view counts **traces**: root-level runs and all their child spans counted as a single unit. This is the same unit used for [billing](billing.md). It does not count individual spans, tokens, or model calls separately.

### When usage is recorded

Granular usage records traces by **insertion time** (when the trace was received and stored by LangSmith), not by when it ran in your application. In practice this difference is usually negligible, but traces sent with significant delay (e.g., buffered SDK uploads) may appear in a later time bucket than expected.

For grouping options, time bucket sizes, and API reference, refer to [Granular billable usage](granular-usage.md).

## Self-hosted limitations

Self-hosted LangSmith has a different set of usage views available compared to [Cloud](cloud.md), due to differences in billing infrastructure.

| **Feature** | **Self-hosted availability** |
| - | - |
| Granular usage (trace attribution) | Available. For version requirements, see [Granular billable usage](granular-usage.md). |
| Usage graph (aggregate traces) | Available with an online license. See [Aggregate usage on Self-hosted](#aggregate-usage-on-self-hosted). |
| Contract usage | Available unless running in offline (air-gapped) mode. See [Billing telemetry](self-host-egress.md#billing-telemetry). |
| Invoices and payment management | Not available (billing is handled outside LangSmith) |

### Aggregate usage on Self-hosted

The usage graph is available on Self-hosted running Helm chart 0.9.5 or later with an online license. LangSmith automatically generates and syncs organization usage charts, available under **Settings** > **Organization** > **Usage Dashboard** > **Monthly Usage**:

* **Usage by Workspace**: trace counts (root runs) per workspace
* **Organization Usage**: total trace counts across the organization

Charts refresh every 5 minutes to include new workspaces and are not editable.

Installations with an offline (air-gapped) license do not show the usage graph, because it reads data from `beacon.langchain.com`. For details, see [Billing telemetry](self-host-egress.md#billing-telemetry). Use [Granular usage](#granular-usage) to view usage recorded in your installation instead.

For programmatic access to trace counts, see [View trace counts across your organization](self-host-organization-charts.md).

## Related resources

* [Granular billable usage API reference](granular-usage.md)
* [Manage billing](billing.md)
* [Data retention and usage limits](usage-and-billing.md#data-retention)
* [Track and limit evaluator spend](evaluator-spend.md)
* [Monitor LLM Gateway activity](llm-gateway-monitoring.md)
* [Organization and workspace operations](organization-workspace-operations.md)

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/view-usage.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
