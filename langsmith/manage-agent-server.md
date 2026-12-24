---
title: "Manage an Agent Server"
description: "Configure the repository, branch, and automatic updates for an Agent Server on LangSmith Cloud, or delete it."
source: "https://docs.langchain.com/langsmith/manage-agent-server"
category: "docs"
tags: [docs, langsmith, manage-agent-server]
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

# Manage an Agent Server

> Configure the repository, branch, and automatic updates for an Agent Server on LangSmith Cloud, or delete it.

Manage the repository, branch, and automatic update settings for an Agent Server on LangSmith Cloud. You can also delete an Agent Server when you no longer need it.

<a id="configure-deployment-settings"></a>

## Configure Agent Server settings

To configure Agent Server settings:

1. From the **Agent Servers** view, select an Agent Server.
2. In the top-right corner, select the gear icon (**Agent Server Settings**).
3. (Optional) To build from a different GitHub repository, select **Change repository** and choose the repository. For details, see [Change the repository](#change-the-repository).
4. Update **Git Ref (Branch or Tag)** as needed. Enter a branch name or a full tag ref such as `refs/tags/v1.0.0`.
5. For a branch, enable or disable **Deploy on push**. This option is unavailable for tags.
6. (Optional) To limit which IP addresses can reach the Agent Server, add them under **Network Access**. This setting is available only for Agent Servers in the GCP regions of LangSmith Cloud. For details, see [Restrict inbound access to an Agent Server](deployment-ip-allowlist.md).
7. (Optional) To use a subdomain you own, [set up a custom domain](agent-server-custom-domain.md).

Branch and tag creation or deletion events do not trigger revisions. Only pushes to an existing branch trigger an update.

When several pushes occur in quick succession, LangSmith queues the updates. After the current build completes, LangSmith builds the most recent commit and skips the other queued commits.

Updates drain or wait for active background runs before the old revision shuts down. For resume behavior and rollout guidance, see [Update an Agent Server with active runs](agent-server-revisions.md#update-an-agent-server-with-active-runs).

### Change the repository

Change the repository after you rename it, transfer it to another GitHub account, or move your agent to a different repository. LangSmith checks that the `hosted-langserve` GitHub app can access the repository and that the repository contains the Agent Server's configuration file on its Git branch. Saving does not create a revision; the next revision builds from the new repository.

If you transferred the repository to another GitHub account, first [give the app access to it](deploy-to-cloud.md#manage-github-repository-access).

To change the repository through the API, send `source_config.repo_url` in a `PATCH /v2/deployments/{deployment_id}` request. For more information, see the [Control plane API reference](api-ref-control-plane.md).

<a id="delete-a-deployment"></a>

## Delete an Agent Server

> [tab] LangSmith UI
>
> To delete an Agent Server:
>
> 1. From the [LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-manage-agent-server), select **Agent Servers**.
> 2. Select the menu icon for the Agent Server, then select **Delete**.
> 3. In the confirmation modal, select **Delete**.

> [tab] LangGraph CLI
>
> To find the Agent Server ID, run:
>
```shell
> langgraph deploy list
```
>
> Delete the Agent Server by ID:
>
```shell
> langgraph deploy delete <AGENT_SERVER_ID>
```
>
> To skip the confirmation prompt, pass `--force`:
>
```shell
> langgraph deploy delete --force <AGENT_SERVER_ID>
```

> [!NOTE]
>
> Deletion is asynchronous. The Agent Server disappears from the **Agent Servers** view immediately, but LangSmith removes its infrastructure and metadata in stages. The Agent Server name might remain unavailable until deletion finishes.

## See also

* [Create an Agent Server](deploy-to-cloud.md)
* [Preview builds](preview-builds.md)

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/manage-agent-server.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
