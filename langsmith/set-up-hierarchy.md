---
title: "Set up hierarchy"
description: "This page describes setting up and managing your LangSmith organization and workspaces:"
source: "https://docs.langchain.com/langsmith/set-up-hierarchy"
category: "docs"
tags: [docs, langsmith, set-up-hierarchy]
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

# Set up hierarchy

This page describes setting up and managing your LangSmith [*organization*](administration-overview.md#organizations) and [*workspaces*](administration-overview.md#workspaces):

* [Set up an organization](#set-up-an-organization): Create and manage organizations for user collaboration, including user management and role assignments.
* [Set up a workspace](#set-up-a-workspace): Configure workspaces to organize your LangSmith resources, manage workspace members, and define collaboration settings.
* [Set up agents](#set-up-agents): Group resources within a workspace by agent.

> [!TIP]
>
> You may find it helpful to refer to the [overview on LangSmith resource hierarchy](administration-overview.md) before you read this setup page.

## Set up an organization

> [!NOTE]
>
> If you're interested in managing your organization and workspaces programmatically, refer to [Manage organizations using the API](manage-organization-by-api.md).

### Create an organization

When you log into the [UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-set-up-hierarchy) for the first time, LangSmith will create a personal organization for you automatically. If you'd like to collaborate with others, you can create a separate organization and invite your colleagues to join.

1. Open the **Organizations** drawer by clicking your profile icon in the bottom left
2. Select the organization profile dropdown at the top of the menu.
3. Click **+ Create organization**.

Shared organizations require a credit card before you can use them. You will need to [set up billing](billing.md#set-up-billing-for-your-account) to proceed.

### Manage security contacts

Security contacts receive security and compliance notices for your organization. Managing contacts requires the `organization:settings:manage` permission.

> [!NOTE]
>
> For self-hosted installations, security contacts require LangSmith v0.18 or later.

To update security contacts:

1. Go to **Settings** > **Organization** > **Security Policies**.
2. In **Security Contacts**, add or remove email addresses. You can save up to 10 unique, valid addresses. LangSmith ignores leading and trailing whitespace and treats addresses as duplicates regardless of case.
3. Click **Save contacts**. To clear the list, remove every address and save.

For self-hosted instances, see [Usage telemetry](self-host-egress.md#usage-telemetry) for details on when contacts are sent to LangChain and how to disable reporting.

### Manage and navigate workspaces

Once you've subscribed to a [plan](https://docs.langchain.com/langsmith/pricing-plans.md) that allows for multiple users per organization, you can set up [workspaces](administration-overview.md#workspaces) to collaborate more effectively and isolate LangSmith resources between different groups of users. To navigate between workspaces and access the resources within each workspace (trace projects, annotation queues, etc.), select the desired workspace from the picker in the bottom left of the [LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-set-up-hierarchy).

### Manage users

Manage membership in your shared organization on the **Members** page of the [organization settings](https://smith.langchain.com/settings). Here you can:

* Invite new users to your organization, selecting workspace membership and (if [RBAC](rbac.md) is enabled) workspace role.
* Edit a user's organization role.
* Remove users from your organization.

Organizations on the [Enterprise plan](https://docs.langchain.com/langsmith/pricing-plans.md) can create custom workspace roles in **Settings** > **Organization** > **Roles (RBAC)**. For more details, refer to the [access control setup guide](user-management.md).

#### Organization roles

Organization-scoped roles are used to determine access to organization settings. The role selected also has an impact on workspace membership:

* **Organization Admin** grants full access to manage all organization configuration, users, billing, and workspaces. Any Organization Admin has `Admin` access to all workspaces in an organization.
* **Organization User** may read organization information, but cannot execute any write actions at the organization level. You can add an Organization User to a subset of workspaces and assigned workspace roles as usual (if [RBAC](rbac.md) is enabled), which specify permissions at the workspace level.

> [!NOTE]
>
> The [Organization User](rbac.md#organization-user) and [Organization Viewer](rbac.md#organization-viewer) roles are only available in organizations on [Plus and Enterprise plans](https://langchain.com/pricing). In Developer organizations (single workspace), all users are assigned the [Organization Admin](rbac.md#organization-admin) role by default. Custom organization-scoped roles are not available.

For a full list of permissions associated with each role, refer to the [Administration overview](administration-overview.md#organization-roles) page.

## Set up a workspace

When you log in for the first time, LangSmith creates a default [workspace](administration-overview.md#workspaces) for you in your personal organization. You can use workspaces to separate resources between different business units to establish clear trust boundaries between them. Within each workspace, [Role-Based Access Control (RBAC)](rbac.md) manages permissions and access levels, which ensures that users only have access to the resources and settings necessary for their role. Most LangSmith activity happens in the context of a workspace, each of which has its own settings and access controls.

For guidance on choosing the right workspace organization model, refer to [Workload isolation](workload-isolation.md).

### Create a workspace

To create a new workspace, navigate to the [**Settings** page](https://smith.langchain.com/settings) **Workspaces** tab in your shared organization and click **Add Workspace**.

Once you have created your workspace, you can manage its members and other configuration by selecting the workspace on the **Settings** page.

> [!NOTE]
>
> Different plans have different limits placed on the number of workspaces that you can use in an organization. For more information, refer to the [pricing page](https://www.langchain.com/pricing-langsmith).

### Manage users

> [!NOTE]
>
> Only [workspace admins](rbac.md#workspace-admin) can manage workspace membership and, if RBAC is enabled, change a user's workspace role.

For users that are already members of an organization, a workspace admin may add them to a workspace in the **Workspace members** tab on the [**Workspaces settings** page](https://smith.langchain.com/settings/workspaces). Users may also be invited directly to one or more workspaces when they are invited to an organization.

A user can also receive a workspace role through a [user group](user-groups.md) that has access to the workspace.

### Configure workspace settings

Workspace settings are on the [**Settings** page](https://smith.langchain.com/settings/workspaces) for the selected workspace. Options include the ability to configure members, [model configurations](model-configurations.md), [shared URLs](manage-trace.md), and resource tags for [grouping resources](#set-up-agents).

Workspace secrets store the API keys that LangSmith uses to call model providers and tools. To add one, see [Workspace secrets](workspace-secrets.md).

### Delete a workspace

> [!WARNING]
>
> Deleting a workspace will permanently delete the workspace and all associated data. This action cannot be undone.

You can delete a workspace through the [LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-set-up-hierarchy) or via [API](smith-api/workspaces/delete-workspace.md). You must be a [workspace admin](rbac.md#workspace-admin) in order to delete a workspace.

In the LangSmith UI:

1. Navigate to **Settings**.
2. Select the workspace you want to delete.
3. Click the delete icon  in the top-right corner of the screen.

## Set up agents

Within a workspace, [agents](agent-registry.md#agent) group resources one level further. An agent organizes its traces by environment and groups the resources you work with, such as datasets and prompts. A workspace may have zero or more agents.

Select an agent from the agent picker in the top bar. To view every resource in the workspace rather than one agent's, select **All agents** in the agent picker.

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/set-up-hierarchy.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
