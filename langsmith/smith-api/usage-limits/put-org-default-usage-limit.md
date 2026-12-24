---
title: "Put org default usage limit"
description: "Set the organization's default monthly trace limit and alert thresholds for new workspaces; with apply_to, also update existing workspaces without their own limit."
source: "https://docs.langchain.com/langsmith/smith-api/usage-limits/put-org-default-usage-limit"
category: "docs"
tags: [docs, langsmith, smith-api, usage-limits, put-org-default-usage-limit]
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

# Put org default usage limit

> Set the organization's default monthly trace limit and alert thresholds for new workspaces; with `apply_to`, also update existing workspaces without their own limit.

`alert_thresholds` replaces the stored list; omitting it clears the thresholds. To give workspaces alerts without enforcing a limit, set `limit_value` to -1 and send `COUNT` thresholds; `PERCENT` thresholds need a limit, and with a limit a `COUNT` threshold must not exceed it.

## OpenAPI

**/langsmith/langsmith-platform-openapi.json put /api/v1/usage-limits/org/default**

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
  /api/v1/usage-limits/org/default:
    put:
      tags:
        - usage-limits
      summary: Put org default usage limit
      description: >-
        Set the organization's default monthly trace limit and alert thresholds
        for new workspaces; with `apply_to`, also update existing workspaces
        without their own limit.

        `alert_thresholds` replaces the stored list; omitting it clears the
        thresholds. To give workspaces alerts without enforcing a limit, set
        `limit_value` to -1 and send `COUNT` thresholds; `PERCENT` thresholds
        need a limit, and with a limit a `COUNT` threshold must not exceed it.
      operationId: put_org_default_usage_limit_api_v1_usage_limits_org_default_put
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UpdateOrgDefaultMonthlyTraceLimit'
        required: true
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OrgDefaultMonthlyTraceLimit'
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
    UpdateOrgDefaultMonthlyTraceLimit:
      properties:
        limit_value:
          type: integer
          maximum: 9007199254740991
          minimum: -1
          title: Limit Value
        apply_to:
          anyOf:
            - $ref: '#/components/schemas/OrgDefaultApplyTo'
            - type: 'null'
        alert_thresholds:
          items:
            $ref: '#/components/schemas/AlertThreshold'
          type: array
          title: Alert Thresholds
          description: >-
            Usage levels that send an alert, at most one per `kind`. Omitting
            this field or sending an empty list removes all alert thresholds
            from the default.
      additionalProperties: false
      type: object
      required:
        - limit_value
      title: UpdateOrgDefaultMonthlyTraceLimit
    OrgDefaultMonthlyTraceLimit:
      properties:
        limit_value:
          anyOf:
            - type: integer
            - type: 'null'
          title: Limit Value
        alert_thresholds:
          items:
            $ref: '#/components/schemas/AlertThreshold'
          type: array
          title: Alert Thresholds
          description: Alert thresholds copied into workspaces that inherit the default.
      type: object
      title: OrgDefaultMonthlyTraceLimit
    HTTPValidationError:
      properties:
        detail:
          items:
            type: string
          type: array
          title: Detail
      type: object
      title: HTTPValidationError
    OrgDefaultApplyTo:
      type: string
      enum:
        - INHERITED_OR_UNSET
      title: OrgDefaultApplyTo
    AlertThreshold:
      properties:
        kind:
          $ref: '#/components/schemas/AlertThresholdKind'
          description: '`PERCENT` of the limit, or an absolute `COUNT` in the limit''s unit.'
        value:
          type: integer
          maximum: 9007199254740991
          minimum: 1
          title: Value
          description: >-
            1-100 for `PERCENT`; for `COUNT`, a positive number no greater than
            the limit's `limit_value` when it has one.
      type: object
      required:
        - kind
        - value
      title: AlertThreshold
      description: A usage level that sends an alert when reached.
    AlertThresholdKind:
      type: string
      enum:
        - PERCENT
        - COUNT
      title: AlertThresholdKind
      description: How an alert threshold value is measured.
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
