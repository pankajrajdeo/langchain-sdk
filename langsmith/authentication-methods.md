---
title: "Authentication methods"
description: "Compare the sign-in methods LangSmith supports on Cloud, BYOC, and self-hosted deployments, including SAML SSO, OIDC SSO, and basic auth."
source: "https://docs.langchain.com/langsmith/authentication-methods"
category: "docs"
tags: [docs, langsmith, authentication-methods]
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

# Authentication methods

> Compare the sign-in methods LangSmith supports on Cloud, BYOC, and self-hosted deployments, including SAML SSO, OIDC SSO, and basic auth.

LangSmith supports multiple authentication methods for easy sign-up and login.

## Cloud

LangSmith Cloud supports the following sign-in methods. [BYOC](byoc.md) organizations sign in through the LangSmith Cloud control plane, so these methods apply to them too.

* **Email and password**: Users sign up and sign in to LangSmith with an email address and password.
* **Social providers**: Users sign in with their GitHub or Google credentials.
* **SAML SSO**: Enterprise customers can configure [SAML SSO](user-management.md#set-up-saml-sso-for-your-organization) and [SCIM](user-management.md#set-up-scim-for-your-organization). [Get a demo](https://www.langchain.com/contact-sales) to learn more.
* **OIDC SSO**: Enterprise customers can request [OIDC SSO](user-management.md#set-up-oidc-sso-for-your-organization) to sign in with their own OpenID Connect identity provider. [Contact support](https://support.langchain.com) to enable it.

## Self-Hosted

Self-hosted customers have more control over how their users can login to LangSmith. For more in-depth coverage of configuration options, see [the self-hosting docs](self-hosted.md) and [Helm chart](https://github.com/langchain-ai/helm/tree/main/charts/langsmith).

### SSO with OAuth 2.0 and OIDC

Production installations should configure SSO in order to use an external identity provider. This enables users to login through an identity platform like Auth0/Okta. LangSmith supports almost any OIDC-compliant provider. Learn more about configuring SSO in the [SSO configuration guide](self-host-sso.md). For an emergency credential in case your IdP becomes unavailable, see [Recovery admin login](self-host-sso-recovery.md).

### Email/Password a.k.a. basic auth

This auth method requires very little configuration as it does not require an external identity provider. It is most appropriate to use for self-hosted trials. Learn more in the [basic auth configuration guide](self-host-basic-auth.md)

### None

> [!WARNING]
>
> This authentication mode will be removed after the launch of Basic Auth.

If zero authentication methods are enabled, a self-hosted installation does not require any login/sign-up. This configuration should only be used for verifying installation at the infrastructure level, as the feature set supported in this mode is restricted with only a single organization and workspace.

## See also

* [User management](user-management.md): Set up access control, SAML or OIDC SSO, and SCIM on LangSmith Cloud.
* [Manage user access in SSO organizations](jit-invite-sso.md): Control JIT provisioning and invites for SSO users.
* [Set up SSO with OAuth2.0 and OIDC](self-host-sso.md): Configure SSO for a self-hosted installation.
* [Basic authentication with email and password](self-host-basic-auth.md): Configure basic auth for a self-hosted installation.
* [Bring Your Own Cloud (BYOC)](byoc.md): Learn which data stays in the LangSmith control plane and which stays in your data plane.

***

[Connect these docs](../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/authentication-methods.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
