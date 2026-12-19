---
title: "LangSmith Engine on BYOC"
description: "Set up LangSmith Engine on a BYOC data plane, including provider, repository, and notification configuration."
source: "https://docs.langchain.com/langsmith/engine-byoc"
category: "docs"
tags: [docs, langsmith, engine-byoc]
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

# LangSmith Engine on BYOC

> Set up LangSmith Engine on a BYOC data plane, including provider, repository, and notification configuration.

On a [BYOC](byoc.md) data plane, [LangSmith Engine](engine.md) analyzes traces to find recurring issues and recommend fixes. LangChain installs Engine. You do not edit Helm values.

> [!NOTE]
>
> [Red Teaming](engine-red-teaming.md), [automatic fix validation](engine-fix-validation.md), and [goals](engine-goals.md) are available on LangSmith Cloud only.

To set up Engine on your data plane:

1. Contact your LangChain account team to enable Engine for the data plane.
2. As an Organization Admin, go to **Settings** > **Engine**, select the data plane, and turn on Engine. You need access to a workspace on that data plane. This setting applies to all workspaces on the selected plane.
3. In **Engine Model Providers**, [configure and test your providers](engine-self-hosted-model-providers.md#choose-model-providers), then turn on at least one provider that passed **Test connection**. To edit providers, you need `organization:manage-model-secrets` in the organization and `issues:read` in the selected workspace. BYOC does not use LangSmith Intelligence for inference.

   If your data plane has a cloud identity configured for Amazon Bedrock, you can use it instead of saved credentials. Check the [Bedrock region and model access requirements](engine-self-hosted-model-providers.md#choose-model-providers).
4. As a Workspace Admin, Workspace Editor, or user with a custom [role](rbac.md) that grants `issues:read` and `issues:create` in the workspace and on the environment's project, [turn on Engine for an agent environment](engine-setup.md#turn-on-engine-on-self-hosted-langsmith-or-byoc).
5. (Optional) Connect source code before you click **Start analyzing** if you want Engine to use it in the first analysis. For GitHub, an Organization Admin [configures the GitHub App](engine-self-hosted-github.md#configure-the-app-on-byoc), and workspace users connect repositories. For GitLab, a Workspace Admin [connects GitLab](engine-repositories.md#connect-gitlab), and workspace users add projects.
6. (Optional) As an Organization Admin, [configure the Slack app](self-host-slack.md#create-your-slack-app-on-byoc) under **Settings** > **Organization Integrations** > **Slack** for your data plane. Then [connect a Slack workspace](self-host-slack.md#connect-a-slack-workspace) before adding [notification destinations](engine-notifications.md#notify-a-slack-channel).

To move Engine issues from LangSmith Cloud or self-hosted LangSmith to a data plane, see [Migrate to BYOC](byoc-migration.md#complete-the-engine-manual-steps).

## See also

* [LangSmith Engine on self-hosted](engine-self-hosted.md)
* [Configure model providers for Engine on self-hosted and BYOC](engine-self-hosted-model-providers.md)
* [Configure GitHub for Engine on self-hosted and BYOC](engine-self-hosted-github.md)

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/engine-byoc.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
