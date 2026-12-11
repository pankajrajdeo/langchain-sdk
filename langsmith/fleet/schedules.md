---
title: "Schedules"
description: "Configure schedules to run your Fleet agents on a recurring basis."
source: "https://docs.langchain.com/langsmith/fleet/schedules"
category: "docs"
tags: [docs, langsmith, fleet, schedules]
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

# Schedules

> Configure schedules to run your Fleet agents on a recurring basis.

Schedules run your agent on a recurring time-based schedule. Use schedules when your agent needs to do work proactively, not just in response to a message or event.

Common use cases include:

* **Daily briefings**: Summarize emails, calendar events, or Slack activity each morning.
* **Memory synthesis**: Periodically review and consolidate the agent's memory files to keep context clean and relevant.
* **Proactive outreach**: Draft weekly status updates, follow-up reminders, or recurring reports.
* **Data monitoring**: Check dashboards, metrics, or feeds on a set cadence and surface anything noteworthy.

> [!TIP]
>
> To start an agent based on an event (such as a Slack message or email), use [channels](channels.md) instead.

## Add a schedule

To add a schedule:

1. In the **Schedules** section, click **+ Add**.

2. Select when the schedule should run.

   > [!NOTE]
   >
   > Schedules are in UTC. Convert your desired execution time to UTC when configuring the schedule.

3. (Optional) Add a **Prompt**. With a custom prompt, you can tell the agent what to do on each scheduled run. For example:

   * "Summarize my unread emails from the last 24 hours and post a digest to #team-updates in Slack."
   * "Review your memory files and consolidate any redundant or outdated entries."

4. Click **Create schedule**.

5. Click **Save changes**.

***

[Connect these docs](../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/fleet/schedules.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
