---
title: "Create federation rule"
description: "Let tokens from an identity provider, with this subject and claims, act as the service account."
source: "https://docs.langchain.com/langsmith/smith-api/service-accounts/create-federation-rule"
category: "docs"
tags: [docs, langsmith, smith-api, service-accounts, create-federation-rule]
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

# Create federation rule

> Let tokens from an identity provider, with this subject and claims, act
as the service account.

Requires the permissions to create a service key with the account's
access. The account then stays until it is deleted, even after its last
key is removed. A service account can have at most 20 rules.

## OpenAPI

**/langsmith/langsmith-platform-openapi.json post /api/v1/service-accounts/{service_account_id}/federation-rules**

````yaml
openapi: 3.1.0
info:
  title: LangSmith
  description: >+
    The LangSmith API is used to programmatically create and manage LangSmith
    resources.

    ## Host

    https://api.smith.langchain.com

    ## Authentication

    To authenticate with the LangSmith API, set the `X-Api-Key` header

    to a valid [LangSmith API
    key](https://docs.langchain.com/langsmith/create-account-api-key#create-a-pat-or-service-key).

  version: 0.1.0
servers:
  - url: /
security: []
tags:
  - name: run
    x-group: Tracing
  - name: runs
    x-group: Tracing
  - name: sessions
    x-group: Tracing
  - name: tracer-sessions
    x-group: Tracing
  - name: threads
    x-group: Threads
  - name: datasets
    x-group: Datasets
  - name: examples
    x-group: Datasets
  - name: evaluators
    x-group: Evaluation
  - name: experiment-view-overrides
    x-group: Evaluation
  - name: experiments
    x-group: Evaluation
  - name: annotation-queues
    x-group: Feedback & Annotation
  - name: annotation_queues
    x-group: Feedback & Annotation
  - name: feedback
    x-group: Feedback & Annotation
  - name: feedback-configs
    x-group: Feedback & Annotation
  - name: alert_rules
    x-group: Monitoring
  - name: bulk-exports
    x-group: Monitoring
  - name: charts
    x-group: Monitoring
  - name: commits
    x-group: Prompts & Playground
  - name: directories
    x-group: Prompts & Playground
  - name: hub_environments
    x-group: Prompts & Playground
  - name: playground-settings
    x-group: Prompts & Playground
  - name: prompt-webhooks
    x-group: Prompts & Playground
  - name: prompts
    x-group: Prompts & Playground
  - name: tag-transitions
    x-group: Prompts & Playground
  - name: comments
    x-group: Prompt Hub
  - name: likes
    x-group: Prompt Hub
  - name: optimization-jobs
    x-group: Prompt Hub
  - name: ownerships
    x-group: Prompt Hub
  - name: repos
    x-group: Prompt Hub
  - name: settings
    x-group: Prompt Hub
  - name: tags
    x-group: Prompt Hub
  - name: integrations
    x-group: Integrations & Tools
  - name: mcp
    x-group: Integrations & Tools
  - name: mcp_vendors
    x-group: Integrations & Tools
  - name: oauth
    x-group: Integrations & Tools
  - name: tools
    x-group: Integrations & Tools
  - name: gateway-policies
    x-group: LLM Gateway
  - name: sandboxes
    x-group: Sandboxes
  - name: issues
    x-group: Issues
  - name: issues-agent
    x-group: Issues
  - name: Organizations
    x-group: Administration
  - name: SCIM Tokens
    x-group: Administration
  - name: TTL Settings
    x-group: Administration
  - name: access_policies
    x-group: Administration
  - name: api-key
    x-group: Administration
  - name: audit-logs
    x-group: Administration
  - name: auth
    x-group: Administration
  - name: aws_marketplace
    x-group: Administration
  - name: data_planes
    x-group: Administration
  - name: me
    x-group: Administration
  - name: orgs
    x-group: Administration
  - name: service-accounts
    x-group: Administration
  - name: tenant
    x-group: Administration
  - name: ttl-settings
    x-group: Administration
  - name: usage-limits
    x-group: Administration
  - name: workspaces
    x-group: Administration
  - name: ace
    x-group: System
  - name: backfills
    x-group: System
  - name: features
    x-group: System
  - name: info
    x-group: System
  - name: model-price-map
    x-group: System
  - name: public
    x-group: System
  - name: agents
    x-hidden: true
  - name: custom-apps
  - name: custom_views
  - name: fleet orgs
  - name: fleet secrets
  - name: fleet tenants
  - name: fleet threads
    x-hidden: true
  - name: fleet users
  - name: productfeedback
    x-hidden: true
  - name: rules
  - name: runsanalytics
  - name: sql
  - name: usage
  - name: user-groups
  - name: users
paths:
  /api/v1/service-accounts/{service_account_id}/federation-rules:
    post:
      tags:
        - service-accounts
      summary: Create federation rule
      description: |-
        Let tokens from an identity provider, with this subject and claims, act
        as the service account.

        Requires the permissions to create a service key with the account's
        access. The account then stays until it is deleted, even after its last
        key is removed. A service account can have at most 20 rules.
      operationId: >-
        create_federation_rule_api_v1_service_accounts__service_account_id__federation_rules_post
      parameters:
        - name: service_account_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
            title: Service Account Id
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/FederationRuleCreateRequest'
      responses:
        '201':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/FederationRule'
          headers:
            Location:
              schema:
                type: string
        '400':
          description: The identity provider isn't one of this organization's.
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/ProblemDetails'
        '403':
          description: Insufficient permission for the account or the requested access.
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/ProblemDetails'
        '404':
          description: Service account not found.
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/ProblemDetails'
        '409':
          description: >-
            The account has the most rules allowed, no workspace access, or
            mixed workspace roles.
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/ProblemDetails'
        '422':
          description: Validation Error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/HTTPValidationError'
      security:
        - API Key: []
        - Organization ID: []
        - Bearer Auth: []
components:
  schemas:
    FederationRuleCreateRequest:
      properties:
        display_name:
          type: string
          maxLength: 255
          minLength: 1
          title: Display Name
        oidc_integration_id:
          type: string
          format: uuid
          title: Oidc Integration Id
          description: An identity provider registered by the organization.
        subject:
          type: string
          maxLength: 256
          minLength: 1
          title: Subject
        claims:
          additionalProperties:
            type: string
            maxLength: 512
            minLength: 1
          propertyNames:
            maxLength: 128
            minLength: 1
          type: object
          maxProperties: 10
          title: Claims
        is_enabled:
          type: boolean
          title: Is Enabled
          default: true
      additionalProperties: false
      type: object
      required:
        - display_name
        - oidc_integration_id
        - subject
      title: FederationRuleCreateRequest
      description: A rule's issuer, subject and claims can't change after it is created.
    FederationRule:
      properties:
        id:
          type: string
          format: uuid
          title: Id
        service_account_id:
          type: string
          format: uuid
          title: Service Account Id
        oidc_integration_id:
          type: string
          format: uuid
          title: Oidc Integration Id
        issuer:
          type: string
          title: Issuer
          description: The identity provider's issuer when the rule was created.
        display_name:
          type: string
          title: Display Name
        subject:
          type: string
          title: Subject
          description: Exact subject, or a prefix when it ends in *.
        claims:
          additionalProperties:
            type: string
          type: object
          title: Claims
          description: >-
            Other top-level token claims the rule requires. Each must be a
            string claim with exactly this value.
        is_enabled:
          type: boolean
          title: Is Enabled
        created_at:
          type: string
          format: date-time
          title: Created At
        updated_at:
          type: string
          format: date-time
          title: Updated At
      type: object
      required:
        - id
        - service_account_id
        - oidc_integration_id
        - issuer
        - display_name
        - subject
        - claims
        - is_enabled
        - created_at
        - updated_at
      title: FederationRule
      description: >-
        Tokens from this issuer, with this subject and claims, act as the
        service account.
    ProblemDetails:
      properties:
        type:
          type: string
          title: Type
        title:
          type: string
          title: Title
        status:
          type: integer
          title: Status
        detail:
          type: string
          title: Detail
      type: object
      required:
        - type
        - title
        - status
        - detail
      title: ProblemDetails
      description: Problem details describing an error response, as defined by RFC 7807.
    HTTPValidationError:
      properties:
        detail:
          items:
            type: string
          type: array
          title: Detail
      type: object
      title: HTTPValidationError
  securitySchemes:
    API Key:
      type: apiKey
      in: header
      name: X-API-Key
    Organization ID:
      type: apiKey
      in: header
      name: X-Organization-Id
    Bearer Auth:
      type: http
      description: >-
        Bearer tokens are used to authenticate from the UI. Must also specify
        x-tenant-id or x-organization-id (for org scoped apis).
      scheme: bearer

````
