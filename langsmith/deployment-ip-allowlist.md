---
title: "Restrict inbound access to an Agent Server"
description: "Limit which IP addresses and CIDR ranges can reach an Agent Server on LangSmith Cloud."
source: "https://docs.langchain.com/langsmith/deployment-ip-allowlist"
category: "docs"
tags: [docs, langsmith, deployment-ip-allowlist]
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

# Restrict inbound access to an Agent Server

> Limit which IP addresses and CIDR ranges can reach an Agent Server on LangSmith Cloud.

An inbound IP allowlist limits which IP addresses and CIDR ranges can reach an Agent Server. Requests from any other address receive `403 Forbidden` from the gateway in front of the Agent Server and never reach it.

Inbound IP allowlists are available only in the GCP US, GCP EU, and GCP APAC [regions](cloud-regions.md) of LangSmith Cloud.

> [!NOTE]
>
> To limit which addresses can reach your whole LangSmith organization, see [Restrict access with an IP allowlist](ip-allowlist.md). For the addresses LangSmith Cloud itself uses, to allowlist in your own firewall, see [LangSmith Cloud IP addresses](cloud-ip-allowlist.md).

## What the allowlist covers

The allowlist applies to every request to the Agent Server's URL, including its [custom domain](agent-server-custom-domain.md) if it has one. It matches the address of the connection that reaches LangSmith. LangSmith ignores the `X-Forwarded-For` header, so clients behind a proxy, VPN, or NAT gateway must be allowed by their public egress address.

LangSmith's own services, such as deployment health checks, can always reach the Agent Server. These LangSmith addresses are shared by all LangSmith organizations, so the allowlist cannot tell your organization's LangSmith traffic from another organization's. An allowlist does not replace authentication. Keep [authentication](auth.md) enabled on the Agent Server.

> [!WARNING]
>
> [Studio](studio.md) connects to the Agent Server from your browser. To use Studio with an Agent Server that has an allowlist, allow the address your browser connects from. Requests from other addresses fail in Studio with a network or CORS error.

## Prerequisites

* You need the `workspaces:security-policy:manage` and `deployments:update` permissions to change the allowlist. The [Workspace Admin](rbac.md#workspace-admin) role includes both. Members without them can view the allowlist but cannot edit it.
* The Agent Server must run in a GCP [region](cloud-regions.md#region-urls) of LangSmith Cloud: GCP US, GCP EU, or GCP APAC. Agent Servers in the AWS US and Azure US regions do not support inbound IP allowlists. Neither do self-hosted, hybrid, or BYOC Agent Servers.
* Inbound IP allowlists must be enabled for your organization. If **Network Access** does not appear in **Agent Server Settings**, [contact LangChain support](https://support.langchain.com) to check availability for your organization.

## Set the allowlist

1. From the **Agent Servers** view, select an Agent Server.
2. In the top-right corner, select the gear icon (**Agent Server Settings**).
3. Under **Network Access**, enter an IP address or CIDR range, then press **Enter**. Repeat for each entry.
4. Select **Save**.

Saving creates a new [revision](agent-server-revisions.md) from the latest image, which restarts the Agent Server. The allowlist takes effect when the revision is deployed, typically within a minute.

To remove the allowlist and allow every address, delete all entries and save.

### Entry format

Each entry is a single IPv4 or IPv6 address or a CIDR range without host bits, such as `203.0.113.10` or `198.51.100.0/24`. The list can hold up to 200 entries.

LangSmith rejects the update if any entry:

* Is not a valid IP address or CIDR range, or has host bits set, such as `198.51.100.1/24`.
* Is a bare IPv4 address ending in `.0` or `.255`. Use CIDR notation instead, such as `198.51.100.0/24` or `198.51.100.255/32`.
* Falls within or overlaps a multicast range.

### Set the allowlist with the API

Send the full list in the `allowed_ip_ranges` field of a `PATCH /v2/deployments/{deployment_id}` request to the [control plane API](api-ref-control-plane.md). Each request replaces the existing list. Send an empty list to remove it.

```bash
curl -X PATCH "https://api.host.langchain.com/v2/deployments/$DEPLOYMENT_ID" \
  -H "X-Api-Key: $LANGSMITH_API_KEY" \
  -H "X-Tenant-Id: $LANGSMITH_WORKSPACE_ID" \
  -H "Content-Type: application/json" \
  -d '{"allowed_ip_ranges": ["203.0.113.10", "198.51.100.0/24"]}'
```

For the GCP EU and GCP APAC regions, use the regional control plane host listed in the [control plane API reference](api-ref-control-plane.md#host).

## Check the allowlist status

**Network Access** shows the allowlist's status while it is set:

| Status | Meaning |
| - | - |
| Waiting for deploy | The list is saved and applies when the current revision finishes deploying. |
| Applying | The revision is deployed and the gateway is applying the list. |
| Active | The gateway enforces the list. |
| Not applied | The list is saved but not applied, for example because the last revision failed. Redeploy the Agent Server to apply it. |
| Not enforced | The list could not be applied. Contact support. |

## See also

* [Manage an Agent Server](manage-agent-server.md)
* [Restrict access to your LangSmith organization with an IP allowlist](ip-allowlist.md)
* [LangSmith Cloud IP addresses](cloud-ip-allowlist.md)
* [Agent Server egress IP addresses](cloud-platform-features.md#allowlist-ip-addresses)

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/deployment-ip-allowlist.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
