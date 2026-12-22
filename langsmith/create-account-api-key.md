---
title: "Create an account and API key"
description: "To get started with LangSmith, you need to create an account. You can sign up for a free account in the LangSmith UI. LangSmith supports sign in with Google, GitHub, and email."
source: "https://docs.langchain.com/langsmith/create-account-api-key"
category: "docs"
tags: [docs, langsmith, create-account-api-key]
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

# Create an account and API key

To get started with LangSmith, you need to create an account. You can sign up for a free account in the [LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-create-account-api-key). LangSmith supports sign in with Google, GitHub, and email.

## API keys

LangSmith supports three types of API keys with different permissions and lifecycles:

* [**Personal Access Tokens (PATs)**](administration-overview.md#personal-access-tokens-pats) inherit the permissions of the user who created them. Use PATs for personal scripts or tools.
* [**Service keys**](administration-overview.md#service-keys) scope to specific [workspaces](administration-overview.md#workspaces) or the entire [organization](administration-overview.md#organizations). Use service keys for agents and production services.
* [**Tracing keys**](#tracing-keys) only submit [traces](observability-concepts.md#traces) in selected workspaces. Use tracing keys for agents that send traces but do not need to read them.

## Create a PAT or service key

To create a PAT or service key in the UI:

**1. Open API Keys settings**

Navigate to the [**Settings** page](https://smith.langchain.com/settings) and select the **API Keys** section.

**2. Configure the key type**

For PATs, you can select a **Default Workspace**, which LangSmith uses when a request omits the `X-Tenant-Id` header. You cannot choose a workspace that [blocks PATs](administration-overview.md#control-pat-access-by-workspace). If you leave it empty, LangSmith selects a workspace you belong to that allows PATs. If none allows PATs, you cannot create a PAT in the organization.

For service keys, choose **Full Organization** or **Specific Workspaces**. For **Specific Workspaces**, select the workspaces and choose the organization role: **Organization Viewer** (the default) or **Organization Restricted**. **Full Organization** keys can use built-in organization roles and, on Enterprise plans, custom organization roles, subject to [role assignment restrictions](rbac.md#restrict-roles). A custom organization role does not itself grant access to workspace resources.

[Enterprise](https://docs.langchain.com/langsmith/pricing-plans.md) users can also [assign specific workspace roles](administration-overview.md#workspace-roles) to service keys, which adjusts their permissions independently of any user.

**3. Set expiration**

Set the key's expiration within any applicable [expiry limit](#set-organization-wide-key-expiry-limits). Select **Custom** to set the expiry for this key only.

**4. Create the key**

Click **Create API Key.** LangSmith will display the API key only once, so make sure to copy it and store it in a safe place.

> [!TIP]
>
> [Enterprise](https://docs.langchain.com/langsmith/pricing-plans.md) Organization Admins can edit the [role](administration-overview.md#workspace-roles) on an existing service key without rotating the key. On the [**Settings** page](https://smith.langchain.com/settings) **API Keys** section, switch to the **Service** tab and click any service key row to open the edit dialog. Update the workspace role or organization role and click **Save**. Workspace-scoped keys support **Organization Viewer** or **Organization Restricted**. Existing workspace-scoped keys keep their current organization role until you change it. The key string itself is unchanged.

## Set organization-wide key expiry limits

On LangSmith Cloud, organization-wide expiry limits cap the lifetime of new keys. To change a limit, your Enterprise organization must have key expiry editing enabled, and you need the `organization:security-policy:manage` permission.

Go to **Settings** > **Organization** > **Security Policies** > **API Key Expiry**. Enter the maximum number of days for personal access tokens, service keys, or tracing keys, then save the change. The tracing key setting appears only on supported deployments. If both organization and deployment limits apply, the lower limit wins. Removing an organization limit leaves any deployment limit in effect.

## Manage PATs and service keys

You can deactivate or delete a PAT, but you can only delete a service key.

### Deactivate or delete a personal access token

Deactivation temporarily stops a PAT from authenticating; deletion permanently removes it. Deactivate a token when you need to keep its record and reactivate it later.

Members can deactivate, reactivate, and delete their own PATs. [Organization Admins](rbac.md#organization-admin) and [Organization Operators](rbac.md#organization-operator) can also manage every member's PATs.

| Action | Effect | Reversible |
| - | - | - |
| **Deactivate** | Stops authentication and keeps the record, owner, and last use visible with a **Deactivated** badge. | Yes. Select **Reactivate key** to use the same token again. |
| **Reactivate** | Allows authentication again with the same token and its original expiration date. | Yes. Deactivate the token again at any time. |
| **Delete** | Permanently removes the token and its record. | No. Create a new token if you need access again. |

Deactivation does not change a token's expiration date, and **Reactivate key** is unavailable once that date has passed. Create a new token instead.

To deactivate or delete a PAT:

1. Go to [**Settings**](https://smith.langchain.com/settings) > **API Keys** and open the **Personal** tab.
2. Find the token under **My keys**. To manage another member's token, switch to **All members**.
3. In the **Actions** column, select **Deactivate key** or **Delete key**. Each action opens its own confirmation dialog.
4. Type the token's description, which the dialog displays. For a token with no description, type the short key from the **Key** column instead.
5. Select **Deactivate** or **Delete** to confirm. A success notification confirms the action.

To reactivate a deactivated PAT, select **Reactivate key** in the **Actions** column. Reactivation takes one click, without a confirmation dialog, and displays a success notification.

Authentication results are cached, so a deactivated or deleted token stops working within a minute rather than instantly. A reactivated token may remain unusable until a cached rejection expires.

[Audit logs](audit-logs.md) record deactivation as `revoke_personal_access_token` and reactivation as `reinstate_personal_access_token`.

### Delete a service key

Service keys can only be deleted, not deactivated. To delete one, go to [**Settings**](https://smith.langchain.com/settings) > **API Keys**, open the **Service** tab, and select **Delete key** in the **Actions** column. Confirm by typing the key's description, as you would for a PAT.

## Tracing keys

Tracing keys are organization-owned credentials for submitting traces in selected workspaces. They limit an agent's access to `runs:create` and `projects:create`.

A tracing key submits run updates through the tracing ingestion APIs. Before tracing, [register the agent](create-an-agent.md) in the UI or with a PAT or service key that has `projects:create`. Tracing keys cannot call the agent creation API.

A tracing key cannot read stored traces, update agent environment settings, create saved views, run experiments, or manage keys. Use a separate credential for operations that require those permissions.

### Create a tracing key

Tracing-key creation requires active organization membership and active membership in every selected workspace. You need `workspaces:tracing-keys:create` in each workspace, including permissions granted through user groups. Built-in Workspace Admin and Workspace Editor roles receive this permission; Workspace Viewers do not. Administrators must grant it explicitly to custom roles. You do not need `runs:create` yourself.

To create a key in LangSmith:

1. Go to **Settings** > **API Keys** and select **API Key**.
2. Select **Tracing Only** and enter a description.
3. Select the workspaces and an expiration date, then select **Create API Key**.
4. Copy the key before closing the dialog.

The tracing option requires a supported deployment. For BYOC workspaces, the data plane must also support tracing keys. Only workspaces where you have the creation permission and the deployment supports tracing keys are available for selection.

You can also create the key with `POST /api/v1/orgs/current/tracing-keys`. Authenticate as a user, including through a PAT if organization policy permits API keys to create keys. Service-account keys cannot create tracing keys.

The request accepts:

* **`workspaces`**: A required list of one or more workspace IDs. The key has no organization-wide scope.
* **`description`**: An optional label for the key.
* **`expires_at`**: An expiration timestamp. Required when an organization or deployment expiry limit applies. If you omit it while a limit applies, LangSmith returns `400 Bad Request`.

The response returns `201 Created`, a `Location` header, and the secret in `key`. Copy the secret when you create it; list responses do not return it. Tracing keys have the `lsv2_tr_` prefix.

Use the key as `LANGSMITH_API_KEY` with the [SDK configuration](#configure-the-sdk) below. For a key scoped to multiple workspaces, set `LANGSMITH_WORKSPACE_ID` to a selected workspace. Direct API requests use `X-Tenant-Id`.

### Scope and lifecycle

A tracing key has fixed permissions across its selected workspaces. It does not inherit the creator's roles or [attribute-based access control (ABAC) policies](abac.md). Its workspace scope and permissions cannot be edited. Create a replacement key to change the scope.

Removing or disabling the creator does not disable tracing with the key. Deleting a selected workspace removes access to that workspace; it does not add access to other workspaces. Expiration and key deletion stop authentication, subject to authentication caching.

### List and delete tracing keys

In **Settings** > **API Keys**, select **Tracing** to view keys. To delete a key, select its delete action and enter its description to confirm. The delete action appears only when you have permission to delete that key.

`GET /api/v1/orgs/current/tracing-keys` lists keys visible to the authenticated user. It returns `items` and `next_cursor`. Use `page_size` to request 1–100 keys per page; the default is 50. Pass `next_cursor` as `cursor` to request the next page. The optional `workspace_ids` filter limits results to matching visible workspaces.

Listing a key does not necessarily grant permission to delete it. Hidden workspace IDs and names are omitted for callers without access to the full scope. Check `can_delete` for deletion authority.

`DELETE /api/v1/orgs/current/tracing-keys/{api_key_id}` deletes a tracing key. Repeated deletion returns `204 No Content`. Deletion is allowed for:

* **Creators**: The creator must remain an active organization member.
* **Organization key managers**: Callers with `organization:service-key:manage`, including service-account automation.
* **Workspace key managers**: Active members with `workspaces:manage-keys` in every remaining selected workspace.

The create, list, and delete endpoints are available over HTTP. Generated SDK key-management methods do not expose them. An issued tracing key works with the SDK's tracing APIs.

## Configure the SDK

Install the SDK for your language:

> [tab] Python
>
**pip**

```bash
> pip install langsmith
```
>
**uv**

```bash
> uv add langsmith
```

> [tab] TypeScript
>
```bash
> npm install langsmith
```

For full details, refer to the [Python SDK](https://docs.langchain.com/langsmith/smith-python-sdk.md) or [JS/TS SDK](https://docs.langchain.com/langsmith/smith-js-ts-sdk.md) reference.

Before tracing, [register an agent](create-an-agent.md). Then, set your API key, enable tracing, and select its identifier and environment:

```bash
export LANGSMITH_API_KEY=<your-api-key>
export LANGSMITH_TRACING=true
export LANGSMITH_AGENT_ID="<your-agent-id>"
export LANGSMITH_AGENT_ENVIRONMENT="local"
```

You may also need the following additional environment variables:

* `LANGSMITH_ENDPOINT` controls which LangSmith server the SDK sends data to. It defaults to `https://api.smith.langchain.com` (GCP US). Set it only if you are on a different deployment. For regional SaaS, set it to the API URL for your region:

  <table>
    <thead>
      <tr>
        <th>LangSmith region</th>

        <th>
          URL
        </th>
      </tr>
    </thead>

    <tbody>
      <tr>
        <td>GCP US</td>

        <td>
          `https://api.smith.langchain.com`
        </td>
      </tr>

      <tr>
        <td>GCP EU</td>

        <td>
          `https://eu.api.smith.langchain.com`
        </td>
      </tr>

      <tr>
        <td>GCP APAC</td>

        <td>
          `https://apac.api.smith.langchain.com`
        </td>
      </tr>

      <tr>
        <td>AWS US</td>

        <td>
          `https://aws.api.smith.langchain.com`
        </td>
      </tr>

      <tr><td>Azure US</td>
      <td>`https://azure.api.smith.langchain.com`</td></tr>
    </tbody>
  </table>

* `LANGSMITH_WORKSPACE_ID` is required only if your API key is scoped to more than one [workspace](administration-overview.md#workspaces). Find your Workspace ID on the [**Settings** page](https://smith.langchain.com/settings) under **General**:

  `LANGSMITH_WORKSPACE_ID=`

To reuse endpoint, API key, and workspace settings across local shells or remote runtimes, refer to [Profile configuration](profile-configuration.md).

## Use API keys outside of the SDK

See [instructions for managing your organization via API](manage-organization-by-api.md).

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/create-account-api-key.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
