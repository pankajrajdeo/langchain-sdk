---
title: "Self-hosted shared responsibility model"
description: "How LangChain and your organization divide responsibility for a self-hosted LangSmith deployment across software, infrastructure, security, and operations."
source: "https://docs.langchain.com/langsmith/self-hosted-shared-responsibility"
category: "docs"
tags: [docs, langsmith, self-hosted-shared-responsibility]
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

# Self-hosted shared responsibility model

> How LangChain and your organization divide responsibility for a self-hosted LangSmith deployment across software, infrastructure, security, and operations.

In a self-hosted deployment, you run all of LangSmith in your own Kubernetes cluster and cloud accounts. LangChain supplies the software, the documentation, and support. LangChain has no access to your environment, so every operational task in that environment is yours. This differs from [BYOC](byoc-shared-responsibility.md), where LangChain operates the data plane through delegated access.

> [!TIP]
>
> For the other hosting options, see the [Cloud](shared-responsibility-model.md) and [BYOC](byoc-shared-responsibility.md) shared responsibility models.

## Access model

* **No standing access**: LangChain holds no credentials, IAM roles, or network paths into your cloud accounts, cluster, or datastores. The exception is [LangSmith Managed ClickHouse](langsmith-managed-clickhouse.md). If you use it, LangChain operates the ClickHouse cluster, including backups and replication, and you maintain the private network connection to it.
* **Customer-initiated sharing only**: LangChain sees only what you choose to send: support tickets, diagnostic bundles, logs, metrics, and screen shares. If you run [Engine](engine-self-hosted.md) on LangSmith Intelligence, Engine also sends the trace content and code it needs to LangChain-managed models, which process it without retaining it.
* **Outbound-only telemetry**: Your instance sends telemetry to `beacon.langchain.com`. Billing telemetry (license verification and usage reporting) is required. Operational and usage telemetry are optional and can be turned off. None of it contains trace content. For details, see [Egress for billing and operational telemetry](self-host-egress.md). [Engine](engine-self-hosted.md) adds a separate outbound connection to LangSmith Intelligence: `https://beacon.aws.langchain.com/intelligence` when Engine runs on LangSmith Intelligence, or `https://beacon.langchain.com/intelligence` for usage reporting when Engine uses your own model providers. See [LangSmith Intelligence for Engine](self-host-egress.md#langsmith-intelligence-for-engine).
* **You remain accountable for your environment**: You own the cluster, the datastores, the network, identity, and all data in the deployment.

## Support boundaries

* **End-of-life versions**: Versions older than N-1 get no patches. The fix for an issue on these versions is an upgrade.
* **Unsupported dependencies**: Datastores below the [minimum versions](self-host-dependency-versions.md) are not supported.
* **Infrastructure faults**: LangChain helps diagnose, but you fix issues in your cluster, network, or datastores.
* **Missing data**: LangChain starts triage when you send a diagnostic bundle and the requested logs or metrics.

## Software and releases

| Area | LangChain responsibilities | Your responsibilities |
| :- | :- | :- |
| **Software** | <ul><li>Ship releases, bug fixes, security patches, and tested upgrade paths</li></ul> | <ul><li>Apply upgrades within the supported version window</li></ul> |
| **Release cadence** | <ul><li>Ship a new stable major version about every 6 weeks, and weekly stable patches with critical fixes and security fixes only</li><li>Publish a preview channel for the next major version</li></ul> | <ul><li>Run stable in production</li><li>Test the preview channel or each new major version in a non-production environment first, if one is available</li><li>If not, review the changelog and back up all datastores before each major upgrade</li></ul> |
| **Version support** | <ul><li>Support the current major version (N) and the previous one (N-1, critical fixes and security fixes only)</li><li>Treat versions older than N-1 as end of life, with no patches or backports</li></ul> | <ul><li>Stay on version N or N-1</li><li>Plan each major upgrade within about 6 weeks of its release, before your current version reaches end of life</li></ul> |
| **Upgrades** | <ul><li>Publish per-release upgrade notes, breaking changes, and migrations in the [self-hosted changelog](self-hosted-changelog.md)</li><li>Keep breaking changes, service additions or removals, and data migrations out of stable patch releases. These ship only in new major versions.</li><li>Support you through upgrade issues by ticket. Rollbacks are not supported, because database migrations only move forward, so LangChain support helps you fix forward.</li><li>For [premium support](https://www.langchain.com/support-plans) customers, review the upgrade plan before a major upgrade, and coordinate the maintenance window in advance so that someone is on call to join if issues arise</li></ul> | <ul><li>Pin exact chart versions</li><li>Schedule and announce a maintenance window for upgrades</li><li>Back up datastores before a major upgrade</li><li>Run the upgrade and validate it</li><li>Open a ticket before a major upgrade if you want LangChain on standby</li></ul> |
| **Security patches** | <ul><li>Remediate vulnerabilities in LangSmith code and images within the timeframes in Section 7.2 of the LangChain Infrastructure & Operations Security Policy, available on the [LangChain Trust Center](https://trust.langchain.com)</li><li>Ship fixes in stable patch releases</li><li>Send security notices to the organization security contacts LangChain receives through [usage telemetry](self-host-egress.md#usage-telemetry)</li></ul> | <ul><li>Apply security patches promptly</li><li>Own the security of the agent code you deploy to Agent Server, including its dependencies and secrets</li><li>Keep [organization security contacts](set-up-hierarchy.md#manage-security-contacts) current (LangSmith v0.18 or later). With usage telemetry turned off or an offline license, LangChain stops receiving updates to these contacts but keeps any it already received. To clear them, see [Usage telemetry](self-host-egress.md#usage-telemetry). To withhold them while keeping usage telemetry on, see [Disable security contact reporting](self-host-egress.md#disable-security-contact-reporting).</li></ul> |
| **Images and supply chain** | <ul><li>Publish images, image signatures, and SBOM attestations</li><li>Publish [FIPS image variants](self-host-fips.md)</li></ul> | <ul><li>[Mirror images](self-host-mirroring-images.md) into a private registry if required, including new images before each upgrade</li><li>Verify signatures and scan images according to your own policy</li></ul> |
| **Licensing** | <ul><li>Issue the license key (an online `lcl_` key or an offline signed license) and its entitlements</li><li>Renew the license key before it expires</li></ul> | <ul><li>Store the key in a secret store</li><li>Allow egress to Beacon if you use an online license</li></ul> |

For release channels and version numbering, see the [release policy](release-versions.md). For upgrade steps, see [Upgrade an installation](self-host-upgrades.md).

## Platform and infrastructure

| Area | LangChain responsibilities | Your responsibilities |
| :- | :- | :- |
| **Sizing and capacity** | <ul><li>Publish reference architectures and [scale profiles](self-host-scale.md) with replica counts and datastore sizes</li><li>Complete a sizing review at onboarding</li></ul> | <ul><li>Provision infrastructure for your expected scale</li><li>Own cloud quotas and costs</li></ul> |
| **Infrastructure** | <ul><li>Publish supported configurations and [minimum versions](self-host-dependency-versions.md)</li></ul> | <ul><li>Manage the Kubernetes cluster, nodes, storage, networking, backups, and disaster recovery</li><li>Provide the extra infrastructure that optional components need. For example: KVM-capable nodes and JuiceFS for [Sandboxes](enable-self-hosted-sandboxes.md), and KEDA and an ingress for [Agent Server](enable-self-hosted-agent-server.md).</li></ul> |
| **Kubernetes** | <ul><li>Support the Kubernetes and OpenShift versions listed in [minimum versions](self-host-dependency-versions.md#compute-and-orchestration)</li><li>Test on EKS, GKE, and AKS</li><li>Ship the Helm chart and reference [Terraform modules](self-host-terraform.md) for AWS, GCP, and Azure</li></ul> | <ul><li>Provision, upgrade, and patch the cluster, node images, and add-ons</li><li>Keep cluster policies, such as admission control, quotas, and security contexts, compatible with LangSmith</li></ul> |
| **Datastores** | <ul><li>Document external datastore setup</li><li>Maintain support for the [minimum versions](self-host-dependency-versions.md) of PostgreSQL, Redis or Valkey, and ClickHouse (before LangSmith v0.19)</li></ul> | <ul><li>Provision and run PostgreSQL, Redis or Valkey, blob storage, and your trace store: ClickHouse before LangSmith v0.19, or [SmithDB](self-host-smithdb.md) with its [PostgreSQL metastore, object storage, and cache storage](self-host-smithdb-infrastructure.md)</li><li>Own the full lifecycle of each datastore: maintaining, upgrading, patching, and scaling it. This includes high availability, backups, disaster recovery, disk growth, and connection limits.</li></ul> |
| **Networking** | <ul><li>Document [ingress](self-host-ingress.md), [custom TLS certificates](self-host-custom-tls-certificates.md), and required egress</li></ul> | <ul><li>Own the load balancer or ingress, DNS, TLS certificates, web application firewall (WAF), private connectivity, network policies, and egress proxy or firewall rules</li></ul> |
| **Scaling** | <ul><li>Set default resources and autoscaling ranges in the Helm chart</li><li>Give scaling guidance for each load profile</li></ul> | <ul><li>Tune replicas and autoscaling</li><li>Scale datastores and nodes as load grows</li></ul> |
| **Configuration** | <ul><li>Document Helm values and [environment variables](self-host-environment-variables.md)</li></ul> | <ul><li>Keep `values.yaml` and per-environment overrides in source control</li><li>Run your own infrastructure-as-code or GitOps pipeline if desired</li></ul> |

## Data and security

| Area | LangChain responsibilities | Your responsibilities |
| :- | :- | :- |
| **Customer data** | <ul><li>Do not access, store, or process customer data, with two exceptions: LangSmith Managed ClickHouse, where LangChain operates the trace store, and [Engine](engine-self-hosted.md) on LangSmith Intelligence, which processes the trace content Engine sends without retaining it</li><li>Keep trace inputs, outputs, prompts, and other sensitive data out of telemetry</li></ul> | <ul><li>Own data classification, access, legal obligations, and any export of data to LangChain, such as in a diagnostic bundle</li></ul> |
| **Data retention** | <ul><li>Provide [TTL and data retention](self-host-ttl.md) controls</li></ul> | <ul><li>Enable and set retention policies</li><li>Monitor storage growth</li><li>Apply lifecycle rules on blob storage</li></ul> |
| **Identity and access** | <ul><li>Support basic auth, OIDC SSO, SCIM, RBAC, and ABAC in the product</li></ul> | <ul><li>Choose the login method: basic auth or [SSO](self-host-sso.md)</li><li>For SSO, register and manage the OIDC client in your identity provider, and configure SCIM</li><li>Manage organization admins, user offboarding, API keys, and [SSO recovery](self-host-sso-recovery.md)</li></ul> |
| **Secrets and encryption** | <ul><li>Support [existing Kubernetes secrets](self-host-using-an-existing-secret.md), TLS and mTLS to datastores, and custom CAs</li></ul> | <ul><li>Generate, store, and rotate all secrets, such as the API key salt, JWT secret, encryption keys, and datastore credentials</li><li>Own encryption at rest for datastores and buckets, and your KMS policy</li></ul> |
| **Model provider access** | <ul><li>Connect to the model providers you configure, for the Playground, Insights, Chat, and evaluators</li></ul> | <ul><li>Supply and govern LLM provider credentials, model allowlists, and provider data agreements</li></ul> |
| **Infrastructure security** | <ul><li>None. LangChain has no access to your infrastructure.</li></ul> | <ul><li>Harden the cluster and nodes</li><li>Own network isolation, runtime security, vulnerability scanning of infrastructure, and cloud and Kubernetes audit logs</li></ul> |
| **Audit logs** | <ul><li>Record application-level [audit events](audit-logs.md) in LangSmith</li></ul> | <ul><li>If desired, retain and forward audit events, cloud logs, and Kubernetes audit logs to your SIEM</li><li>Own alerting and escalation</li></ul> |
| **Telemetry egress** | <ul><li>Document every payload sent to Beacon</li></ul> | <ul><li>Allowlist `beacon.langchain.com`, or use an offline license</li><li>With Engine, also allowlist the LangSmith Intelligence endpoint set in `engine.intelligenceBaseUrl`</li><li>Turn off optional telemetry if your policy requires it</li></ul> |
| **Security incidents** | <ul><li>Report confirmed vulnerabilities in LangSmith to the security contacts LangChain receives, and ship fixes</li></ul> | <ul><li>Run your own security monitoring and incident response</li><li>Report suspected product vulnerabilities to LangChain</li></ul> |
| **Compliance** | <ul><li>Provide product security documentation, SBOMs, and FIPS images</li></ul> | <ul><li>Own compliance and audits for your environment</li></ul> |

## Operations and support

| Area | LangChain responsibilities | Your responsibilities |
| :- | :- | :- |
| **Observability** | <ul><li>Provide metrics, dashboards, alert definitions, and a diagnostic bundle tool</li><li>Publish a [telemetry metrics reference](self-host-telemetry-metrics.md), [Datadog and Grafana dashboards](self-host-observability-dashboards.md), and [Mission Control](self-hosted-mission-control.md)</li></ul> | <ul><li>Run the monitoring stack and keep alerts on</li><li>Share metrics and logs with LangChain when needed, through operational telemetry or a diagnostic bundle</li></ul> |
| **Operations** | <ul><li>Publish runbooks and a knowledge base for common operational issues</li><li>Train your operators at onboarding</li></ul> | <ul><li>Name a trained operator as first-line response to alerts from your cluster, network, and datastores</li></ul> |
| **Incidents** | <ul><li>Triage once you send the required data</li><li>Provide fixes for product defects</li><li>Ship ad hoc patches for critical customer issues</li></ul> | <ul><li>Detect and resolve incidents in your cluster, network, and datastores</li><li>Open a ticket when needed, with a diagnostic bundle, the affected time window, and the deployed chart version</li></ul> |
| **Backup and disaster recovery** | <ul><li>Publish a [disaster recovery guide](self-host-disaster-recovery.md) with RPO and RTO profiles</li></ul> | <ul><li>Set your RPO and RTO</li><li>Back up PostgreSQL, ClickHouse, and blob storage together to a coordinated point in time</li><li>With SmithDB, back up its PostgreSQL metastore and object storage, which hold all SmithDB data</li><li>Back up Helm values, secrets, TLS material, and the license key</li><li>With Sandboxes, also back up the JuiceFS metadata Redis, which holds durable data</li><li>Run disaster recovery drills</li></ul> |
| **Maintenance windows** | <ul><li>Do not schedule changes in your environment</li></ul> | <ul><li>Choose when to upgrade</li><li>Announce maintenance windows and change freezes to your users</li></ul> |
| **Offboarding** | <ul><li>End the license and support</li></ul> | <ul><li>Uninstall LangSmith, and delete or retain data under your own policy</li></ul> |

## See also

* [Self-hosted LangSmith](self-hosted.md)
* [Release policy](release-versions.md)
* [Disaster recovery for self-hosted LangSmith](self-host-disaster-recovery.md)
* [BYOC shared responsibility model](byoc-shared-responsibility.md)
* [Cloud shared responsibility model](shared-responsibility-model.md)

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/self-hosted-shared-responsibility.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
