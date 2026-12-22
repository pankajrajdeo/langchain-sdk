---
title: "LangSmith security overview"
description: "Review LangSmith compliance certifications, deployment models, and the security controls for identity, access, API keys, auditing, data protection, and agent governance."
source: "https://docs.langchain.com/langsmith/security-overview"
category: "docs"
tags: [docs, langsmith, security-overview]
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

# LangSmith security overview

> Review LangSmith compliance certifications, deployment models, and the security controls for identity, access, API keys, auditing, data protection, and agent governance.

LangSmith is the platform for testing, deploying, monitoring, and improving your agents. Securing your agents covers who can reach your organization, what happens to their traces, and which models and tools they can use. LangChain backs the platform with a SOC 2 Type II attestation and ISO/IEC 27001 and 42001 certifications.

LangChain and your organization share responsibility for securing LangSmith, and the split depends on your [deployment model](#deployment-models). The shared responsibility models for [Cloud](shared-responsibility-model.md), [BYOC](byoc-shared-responsibility.md), and [self-hosted](self-hosted-shared-responsibility.md) define who owns each duty.

> [!TIP]
>
> For a reviewer's account of where LangSmith data lives and who can reach it, start with the LangSmith Security Overview in the [LangChain Trust Center](https://trust.langchain.com/resources).

## Compliance and certifications

LangChain maintains a SOC 2 Type II attestation, audited annually, and holds ISO/IEC 27001:2022 and ISO/IEC 42001:2023 certifications. LangChain complies with GDPR, CCPA, and HIPAA.

The [LangChain Trust Center](https://trust.langchain.com) publishes LangChain's security reports and policies, and lists LangChain's subprocessors and their processing locations. You can request access to the following documents there:

* SOC 2 Type II audit report and bridge letter
* ISO/IEC 27001:2022 certificate and Statement of Applicability
* ISO/IEC 42001:2023 certificate and Statement of Applicability
* Penetration test executive summary
* Consensus Assessments Initiative Questionnaire (CAIQ)
* Security policies

For security questions or report requests, contact [trust@langchain.dev](mailto:trust@langchain.dev). To report a security incident, contact [security@langchain.dev](mailto:security@langchain.dev). To report a LangSmith vulnerability, use the [LangChain VDP](https://app.intigriti.com/researcher/programs/langchain/langchain-vdp) on Intigriti. For other security concerns, see [Security policy](../security-policy.md).

## Deployment models

Your deployment model determines who operates each layer of LangSmith, and so who configures and secures each control on this page.

| Model | Control plane | Data plane | Where data lives |
| - | - | - | - |
| [Cloud](cloud.md) | LangChain | LangChain | The [region](cloud-regions.md) you choose at sign-up: GCP US, EU, or APAC, AWS US, or Azure US. |
| [BYOC](byoc.md) | LangChain | LangChain, in your cloud account | Your cloud account, in the region you choose. |
| [Self-hosted](self-hosted.md) | You | You | Your environment, in any region you run. |

[Hybrid](hybrid.md) changes only where your Agent Servers run. You host the Agent Servers, and they send traces to LangSmith Cloud or a self-hosted instance, so trace data lives wherever that instance runs.

BYOC is generally available (GA) on AWS, and in beta on GCP and Azure. Self-hosted LangSmith and BYOC require an [Enterprise plan](https://docs.langchain.com/langsmith/pricing-plans.md).

Cloud stores your organization's data in the region where you signed up. You cannot move an organization to another region. For the data stored outside your region, such as authentication and billing data, see [Regional storage](cloud-regions.md#regional-storage) and the [Regions FAQ](regions-faq.md).

## Identity and access

### Authentication

Single sign-on (SSO) lets users authenticate through your own identity provider (IdP), and you can require SSO for every login.

* **Cloud and BYOC**: Use [SAML SSO](user-management.md#set-up-saml-sso-for-your-organization) with any SAML 2.0 IdP, such as Okta or Microsoft Entra ID, or use [OIDC SSO](user-management.md#set-up-oidc-sso-for-your-organization). SAML and OIDC SSO require an Enterprise plan, and OIDC SSO is available on request.
* **Self-hosted**: Use [SSO with OAuth 2.0 and OIDC](self-host-sso.md).

For every sign-in option, see [Authentication methods](authentication-methods.md).

### Authorization

An [organization](administration-overview.md#organizations) contains one or more [workspaces](administration-overview.md#workspaces). Resources such as agents, datasets, and prompts belong to a workspace, and users get a role in each workspace they join. Use separate workspaces to isolate business units, teams, or use cases. For patterns, see [Workload isolation](workload-isolation.md).

Workspace RBAC, custom roles, role restriction, ABAC, and user groups require an Enterprise plan. Other plans give every user the Admin workspace role.

* **[Role-based access control (RBAC)](rbac.md)**: Assign the built-in Admin, Editor, or Viewer workspace roles, or build custom roles from granular permissions. [Mark sensitive roles as restricted](rbac.md#restrict-roles) so that only members allowed to assign restricted roles, such as Workspace Admins, can assign them.
* **[Attribute-based access control (ABAC)](abac.md)**: Narrow access within a workspace with access policies based on resource tags or root run metadata.
* **[User groups](user-groups.md)**: Assign workspace membership and roles to a group of users instead of to each user.

### User provisioning

Provisioning connects LangSmith to your IdP, so that access follows your employee lifecycle.

* **[SCIM](user-management.md#set-up-scim-for-your-organization)**: Add, update, and remove users and their roles from your IdP. On Cloud, SCIM requires SAML or OIDC SSO.
* **[SSO Groups Sync](user-management.md#sso-groups-sync-alternative)**: Read group membership from the SSO token at each login, as an alternative to SCIM.
* **[JIT provisioning](jit-invite-sso.md)**: Add users to your organization and its default workspaces the first time they sign in with SSO.

## API keys

API keys authenticate your applications and scripts to LangSmith. There are three types:

* **[Personal access tokens (PATs)](administration-overview.md#personal-access-tokens-pats)**: Inherit the permissions of the user who created them. Use PATs for personal scripts and tools.
* **[Service keys](administration-overview.md#service-keys)**: Scope to specific workspaces or the whole organization, independent of any user. Use service keys for agents, CI, and production services.
* **[Tracing keys](create-account-api-key.md#tracing-keys)**: Submit traces through the tracing ingestion APIs only. Use tracing keys to instrument agents that only need to send traces.

You control how long a key lasts and what it can reach:

* **Expiry**: Every key can carry an expiration date. On eligible Enterprise organizations, admins can [set maximum lifetimes for new keys](create-account-api-key.md#set-organization-wide-key-expiry-limits). An expired key cannot be reactivated.
* **Revocation**: Delete any key at any time. Organization Admins and Organization Operators can deactivate, reactivate, or delete any member's PAT.
* **Scope**: Assign a service key an [organization role](rbac.md#organization-roles) and, on an Enterprise plan, a [workspace role](administration-overview.md#workspace-roles), including a custom role, so it holds only the permissions an integration needs.

To create and manage keys, see [Create an account and API key](create-account-api-key.md).

## Audit logging

[Audit logs](audit-logs.md) record administrative and configuration actions in your organization, such as membership and role changes, API key changes, and SSO configuration. Each event records the time, actor, operation, affected resources, and result. LangSmith retains audit logs for up to 400 days.

Audit logs require an Enterprise plan. Self-hosted LangSmith requires Helm chart version 0.12.33 or later.

The audit logs API returns events in the [OCSF](https://schema.ocsf.io/) v1.7.0 API Activity format. To pull events into Splunk or another security information and event management (SIEM) tool, see [Send audit logs to a SIEM](audit-logs-siem.md).

## Data protection

### Data in transit and at rest

Your application sends traces to LangSmith through the SDK, the REST API, or [OpenTelemetry](trace-with-opentelemetry.md). Tracing is opt-in, and you decide what each trace contains. In BYOC and self-hosted deployments, trace ingestion ends in your own data plane.

LangSmith Cloud encrypts data at rest with AES-256 and in transit with TLS 1.2 or later. Where you run the data plane, you can also bring your own keys:

* **BYOC on AWS**: Encrypt the data plane with your own AWS KMS keys. See [Bring your own keys (CMK)](byoc-byok-aws.md).
* **Agent Server**: Encrypt agent data such as checkpoints with built-in AES encryption or your own encryption handlers. See [Encryption at rest](encryption.md).

### Data retention and deletion

Default trace retention depends on your deployment model, not your plan. You choose a base or an extended retention tier for your traces. On Cloud, base retention is 14 days and extended retention is 180 days. For BYOC and self-hosted defaults, see [Retention periods](usage-and-billing.md#retention-periods).

Enterprise plans let you [set the extended retention period](data-purging-compliance.md#customize-extended-retention-policy) for each workspace, from 30 to 180 days on Cloud. Organization Admins and Operators can also [turn off extended retention](data-purging-compliance.md#disable-extended-trace-retention) for the organization or an individual workspace. You can delete traces and dataset examples through the API at any time. See [Data purging for compliance](data-purging-compliance.md).

Datasets persist until you delete them, even after their source traces expire.

### Sensitive data in traces

LangSmith offers controls at each stage of a trace's life to keep sensitive data out of view.

* **Before data leaves your environment**: [Mask or hide trace inputs and outputs](mask-inputs-outputs.md) in the SDK, [redact secrets](redact-secrets.md) such as API keys and tokens, or [redact with an OpenTelemetry collector](otel-gateway-trace-redaction.md) that you run.
* **Inside LangSmith**: Restrict who can read trace inputs and outputs with the `runs:read-inputs` and `runs:read-outputs` [permissions](rbac.md), and hide them in specific projects with an [access policy](abac.md#control-access-to-run-inputs-and-outputs). Users without these permissions still see run trees, latency, cost, and metadata. To limit which traces a user can read within a project, use a [root run metadata policy](abac.md#control-trace-access-with-root-run-metadata).
* **When sharing**: Traces are private to your workspace until someone creates a public link. Review every public link under **Settings** > **Shared URLs**, and unshare the ones you no longer need. See [Share a trace](manage-trace.md#share-a-trace).

For a walkthrough of the input, output, and trace-level access controls, read [Protect sensitive data in your traces](https://www.langchain.com/blog/protect-sensitive-data-in-your-traces-new-controls-in-langsmith) on the LangChain blog.

### Data in evaluation and review features

Evaluation and review features work on copies of trace data, and some send it to systems you choose:

* **[Datasets](manage-datasets.md)**: Store copies of the trace inputs and outputs you add as examples. Datasets persist after the source traces expire.
* **[LLM-as-judge evaluators](llm-as-judge.md)**: Send the run data that an evaluator scores to the model provider you select for that evaluator. This applies to [online evaluators](online-evaluations-llm-as-judge.md) on production traces too.
* **[Automation rules](rules.md)**: Add matching traces to a dataset or an annotation queue, extend their retention, or send them to a [webhook](webhooks.md) endpoint that you choose.
* **[Annotation queues](annotation-queues.md)**: Show queued runs to reviewers in your workspace. Workspace roles and [access policies](abac.md) govern who can read the queue and the datasets that reviewers work on.

In BYOC and self-hosted deployments, datasets, experiments, and annotation queues stay in your data plane.

## Agent and model governance

These controls govern which models and tools your agents use, and keep provider credentials away from end users.

* **[Model configurations](model-configurations.md)**: Choose which model providers and models are available across LangSmith features, such as the Playground and evaluators. LangSmith stores provider secrets server-side.
* **[LLM Gateway](llm-gateway.md)** (beta): Route model calls through LangSmith to apply [spend policies](llm-gateway-spend-policies.md) and [data policies](llm-gateway-data-policy.md) that redact sensitive data.
* **[Tool Gateway](tool-gateway.md)** (beta): Store MCP server credentials in LangSmith, and set [policies](tool-gateway-policies.md) that block tool calls or require approval.
* **[Agent Auth](tool-gateway-connect-accounts.md)** (beta): Store the OAuth tokens and API keys that agents use to call external services.
* **[Sandboxes](sandboxes.md)**: Run agent-generated code in isolated environments.
* **[LLM auth proxy](llm-auth-proxy-self-hosted.md)**: Run an Envoy-based proxy in your environment that authenticates every model call, so provider credentials are never exposed to end users. The LLM auth proxy requires an Enterprise plan.

To flag sensitive or unsafe content in production, run [online evaluators](online-evaluations-llm-as-judge.md) on live traces, and use [automation rules](rules.md) to send matching traces to an annotation queue or a webhook.

[Fleet](fleet/access-and-oversight.md) and [Engine](engine-security.md) build on the same workspace permissions, retention, and masking controls. Each has its own security page.

## Data processing and model training

For AI features where LangChain manages the model, inference runs through model providers configured for zero data retention (ZDR). Their agreements with LangChain prohibit training on customer data. When you bring your own model provider, that provider's data terms apply.

LangChain offers an Enterprise agreement, the [Enterprise Terms of Service](https://www.langchain.com/terms-of-service) with the [Enterprise DPA](https://www.langchain.com/enterprise-data-processing-addendum), for customers who need contractual commitments on how LangSmith handles their data. Under those terms, LangChain does not use customer data to train, develop, or improve its products, including its models. To learn more, [contact sales](https://www.langchain.com/contact-sales).

## Security best practices

Use this checklist when you roll out LangSmith to your organization. SSO, custom roles, maximum key expiry, audit logs, and retention settings need an Enterprise plan.

* **Require SSO**: Enforce SSO-only login, and provision users with SCIM or SSO Groups Sync so that access ends when someone leaves your IdP.
* **Grant least privilege**: Give users the lowest role they need. Use custom roles for narrow duties, and mark administrator-level roles as restricted.
* **Choose workspace boundaries deliberately**: Follow the [workload isolation](workload-isolation.md) patterns, which recommend one workspace per business unit. Keep environments and customers in the same workspace rather than creating one workspace for each, which can grow to hundreds of workspaces.
* **Hide sensitive inputs and outputs**: Remove `runs:read-inputs` and `runs:read-outputs` from roles that only need to debug performance, and grant them back per project with access policies.
* **Use one service key per service**: Do not share keys between services, and do not use a PAT for a production service. Give each service key only the role it needs.
* **Set key expirations and rotate keys**: Give every key an expiration date. If your organization supports [key expiry limits](create-account-api-key.md#set-organization-wide-key-expiry-limits), set them for personal access tokens, service keys, and tracing keys. Store keys in environment variables or a secrets manager, never in source code. If you suspect a key is exposed, delete it and create a new one.
* **Redact at the source**: Mask PII and secrets in the SDK or an OpenTelemetry collector before traces leave your environment. Do not send prohibited data, such as payment card data.
* **Disable or review public sharing**: Turn off public sharing for the whole organization under **Settings** > **Security Policies** > **Public Sharing**, or with the `disable_public_sharing` field in the [organization API](manage-organization-by-api.md#security-settings). If you keep sharing on, audit **Settings** > **Shared URLs** regularly. Either way, redact sensitive content before you share a trace with anyone, including LangChain support.
* **Monitor audit logs**: Forward audit logs to your SIEM, and alert on role changes, key creation, and SSO configuration changes.
* **Match retention to your policy**: On an Enterprise plan, set the extended retention period to the shortest period your use case allows. On every plan, delete dataset examples you no longer need.

## See also

* [Cloud shared responsibility model](shared-responsibility-model.md)
* [BYOC shared responsibility model](byoc-shared-responsibility.md)
* [Self-hosted shared responsibility model](self-hosted-shared-responsibility.md)
* [Scalability and resilience](scalability-and-resilience.md)
* [LangChain Trust Center](https://trust.langchain.com)

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/security-overview.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
