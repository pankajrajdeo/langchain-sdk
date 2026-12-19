---
title: "View trace counts across your organization"
description: "This feature is available on Helm chart versions 0.9.5 and later."
source: "https://docs.langchain.com/langsmith/self-host-organization-charts"
category: "docs"
tags: [docs, langsmith, self-host-organization-charts]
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

# View trace counts across your organization

> [!NOTE]
>
> This feature is available on Helm chart versions 0.9.5 and later.

LangSmith automatically generates and syncs organization usage charts for self-hosted installations with an online license. Installations with an offline (air-gapped) license do not show these charts, because they read data from `beacon.langchain.com`. For details, see [Billing telemetry](self-host-egress.md#billing-telemetry). To view usage recorded in your installation, use [Granular usage](granular-usage.md) or the [PostgreSQL support queries](#method-2-use-postgresql-support-queries).

These charts are available under **Settings** > **Organization** > **Usage Dashboard** > **Monthly Usage**:

* Usage by Workspace: this counts traces (root runs) by workspace
* Organization Usage: this counts all traces (root runs) for the organization

The charts are refreshed to include any new workspaces every 5 minutes. Note that the charts are not editable.

## Programmatically fetch trace counts

You can retrieve trace counts programmatically using two different methods:

### Method 1: Use the LangSmith REST API

If your self-hosted installation uses an online key, you can use the [LangSmith REST API](smith-api/orgs/get-org-usage.md) to fetch organization usage data.

```bash
curl -X GET "https://your-langsmith-instance.com/api/v1/orgs/current/billing/usage" \
  -H "Accept: application/json" \
  -H "X-API-Key: your-api-key" \
  -G \
  -d "starting_on=2025-09-01T00:00:00Z" \
  -d "ending_before=2025-10-01T00:00:00Z" \
  -d "on_current_plan=true"
```

### Method 2: Use PostgreSQL support queries

For installations using offline keys or when you need more detailed export capabilities, you can run support queries directly against the PostgreSQL database. All available scripts are in the [support queries repository](https://github.com/langchain-ai/helm/tree/main/charts/langsmith/scripts/support_queries/postgres).

```bash
sh run_support_query_pg.sh "postgres://postgres:postgres@localhost:5432/postgres" \
  --input support_queries/postgres/pg_get_historic_trace_counts_daily.sql \
  --output trace_counts.csv
```

For more detailed information about running support queries, see the [Run support queries against PostgreSQL](script-running-pg-support-queries.md) guide.

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/self-host-organization-charts.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
