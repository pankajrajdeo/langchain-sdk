---
title: "Optional features for BYOC deployments"
description: "Request optional BYOC deployment features from LangChain support and check the Terraform settings each feature needs with BYOIAM."
source: "https://docs.langchain.com/langsmith/byoc-optional-features"
category: "docs"
tags: [docs, langsmith, byoc-optional-features]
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

# Optional features for BYOC deployments

> Request optional BYOC deployment features from LangChain support and check the Terraform settings each feature needs with BYOIAM.

BYOC data planes support optional features for Agent Server deployments:

* [Deploy from GitHub](byoc-deploy-from-github.md)
* [Serverless and dedicated deployments](byoc-serverless-dedicated.md)
* [Monitoring and logs](byoc-monitoring-logs.md)
* [Kubernetes namespaces and identities](byoc-namespaces-identities.md)

LangChain enables these features on each data plane. Check the prerequisites on each feature's page and [contact LangChain support](https://support.langchain.com) with your organization ID, data plane name, and the features you want. If a feature requires Terraform changes, update your existing BYOC module configuration, run `terraform apply`, and confirm to support that the changes are in place. Terraform grants permissions or creates supporting resources. It does not turn on the feature in LangSmith.

If you bring your own IAM (BYOIAM), check the requirements for your cloud:

| Feature | AWS with BYOIAM | Azure with BYOIAM | Google Cloud with BYOIAM |
| - | - | - | - |
| [GitHub builds](byoc-deploy-from-github.md) | Set `deployment_builds = true`. | Set `deployment_builds = true` on the active data plane. | Set `deployment_builds = true`. |
| [Scale to zero](byoc-serverless-dedicated.md#enable-scale-to-zero) | No extra Terraform setting. | Confirm eligibility with support. | Set `scale_to_zero = true`. |
| [Dedicated deployments](byoc-serverless-dedicated.md#enable-dedicated-deployments) | Set `dedicated_deployments = true`. | Set `dedicated_deployments = true` on the data plane. | Set `dedicated_deployments = true`. |
| [Monitoring and logs](byoc-monitoring-logs.md) | Not supported. | Set `deployment_observability = true` on the data plane. | Not supported. |
| [Custom namespaces](byoc-namespaces-identities.md#deploy-to-a-custom-namespace) | No Terraform change. | No Terraform change. | No Terraform change. |

Use the [AWS BYOIAM module](https://github.com/langchain-ai/terraform/tree/v0.18.9/modules/byoc/aws/byoiam), [Azure access module](https://github.com/langchain-ai/terraform/tree/v0.18.9/modules/byoc/azure/langsmith-byoc-access), or [Google Cloud service account module](https://github.com/langchain-ai/terraform/tree/v0.18.9/modules/byoc/gcp/langsmith-byoc-service-account) at a release that includes the inputs you need, such as v0.18.9.

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/byoc-optional-features.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
