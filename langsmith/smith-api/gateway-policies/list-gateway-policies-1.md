---
title: "List gateway policies"
description: "Lists the gateway policies in the current organization, ordered by priority, then newest first. The list includes runtime-materialized children of default_spend_cap and default_rate_limit policies..."
source: "https://docs.langchain.com/langsmith/smith-api/gateway-policies/list-gateway-policies-1"
category: "docs"
tags: [docs, langsmith, smith-api, gateway-policies, list-gateway-policies-1]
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

# List gateway policies

> Lists the gateway policies in the current organization, ordered by priority, then newest first.
The list includes runtime-materialized children of default_spend_cap and default_rate_limit
policies, which carry parent_policy_id. Each spend cap policy carries current_spend_usd, the
spend in its active window.
Page with page_size and cursor: pass next_cursor from the previous response as cursor, until
next_cursor is null. Policies created or deleted between requests can shift what later pages hold.

## OpenAPI

**/langsmith/langsmith-platform-openapi.json get /api/v2/platform/gateway-policies**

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
  /api/v2/platform/gateway-policies:
    get:
      tags:
        - gateway-policies
      summary: List gateway policies
      description: >-
        Lists the gateway policies in the current organization, ordered by
        priority, then newest first.

        The list includes runtime-materialized children of default_spend_cap and
        default_rate_limit

        policies, which carry parent_policy_id. Each spend cap policy carries
        current_spend_usd, the

        spend in its active window.

        Page with page_size and cursor: pass next_cursor from the previous
        response as cursor, until

        next_cursor is null. Policies created or deleted between requests can
        shift what later pages hold.
      parameters:
        - description: Only policies of this type
          name: policy_type
          in: query
          schema:
            type: string
            enum:
              - spend_cap
              - default_spend_cap
              - guard
              - route_config
              - model_fallback
              - rate_limit
              - default_rate_limit
            title: Policy Type
        - description: >-
            Only policies with a subject matcher for this key; pair it with
            subject_matcher_value
          name: subject_matcher_key
          in: query
          schema:
            type: string
            title: Subject Matcher Key
        - description: The value the subject_matcher_key matcher must have
          name: subject_matcher_value
          in: query
          schema:
            type: string
            title: Subject Matcher Value
        - description: Number of policies per page
          name: page_size
          in: query
          schema:
            type: integer
            maximum: 100
            minimum: 1
            title: Page Size
            default: 20
        - description: The next_cursor value from the previous page
          name: cursor
          in: query
          schema:
            type: string
            title: Cursor
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                $ref: >-
                  #/components/schemas/gateway_policies.ListGatewayPoliciesResponse
        '400':
          description: Invalid page_size or cursor
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/shared.ProblemDetails'
        '401':
          description: Missing or invalid credentials
          content:
            application/json:
              schema:
                type: string
        '403':
          description: LLM Gateway not enabled, or caller lacks organization:read
          content:
            application/json:
              schema:
                type: string
        '500':
          description: Internal Server Error
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/shared.ProblemDetails'
      security:
        - API Key: []
        - Bearer Auth: []
components:
  schemas:
    gateway_policies.ListGatewayPoliciesResponse:
      type: object
      required:
        - items
        - next_cursor
      properties:
        items:
          description: Policies on this page, ordered by priority, then newest first.
          type: array
          items:
            $ref: '#/components/schemas/gateway_policies.GatewayPolicyRecord'
        next_cursor:
          description: The cursor for the next page, or null after the last page.
          anyOf:
            - type: string
            - type: 'null'
    shared.ProblemDetails:
      description: RFC 7807 problem details returned on V2 API errors.
      type: object
      properties:
        detail:
          type: string
        details:
          description: >-
            Details is a LangSmith extension carrying structured fields for
            ErrorClass.
          allOf:
            - $ref: '#/components/schemas/shared.ParseErrorDetails'
        error_class:
          description: |-
            ErrorClass is a LangSmith extension sub-categorizing a status code.
            Additional values require expanding this enum and adding a oneOf
            discriminator on Details to keep the class↔details contract typed.
          type: string
          enum:
            - PARSE_FAILURE
        instance:
          type: string
        remedy:
          description: Remedy is a LangSmith extension for user-recoverable errors.
          type: string
        status:
          type: integer
        title:
          type: string
        type:
          type: string
    gateway_policies.GatewayPolicyRecord:
      type: object
      properties:
        action:
          type: string
        config:
          type: object
        created_at:
          type: string
        created_by:
          anyOf:
            - type: string
            - type: 'null'
        current_spend:
          description: |-
            CurrentSpend is the list of spends recorded for each of the
            tracked spend limit windows, used in v2 of spend_cap policy type.
          type: array
          items:
            $ref: '#/components/schemas/gateway_policies.SpendUsage'
        current_spend_usd:
          description: |-
            CurrentSpendUSD is the spend in the policy's current window. Set for
            any spend_cap policy regardless of enabled state — disabled policies
            still surface usage so users can see what would have been counted.
            Nil for non-spend_cap policies or when the spend lookup failed.
          type: number
        current_usage:
          description: >-
            CurrentUsage is the consumed units in each configured limit's
            current

            window. Set for any rate_limit policy regardless of enabled state,
            one

            entry per limit in the config. Nil for non-rate_limit policies or
            when

            the usage lookup failed.
          type: array
          items:
            $ref: '#/components/schemas/gateway_policies.RateLimitUsage'
        description:
          anyOf:
            - type: string
            - type: 'null'
        enabled:
          type: boolean
        id:
          type: string
        is_system_generated:
          type: boolean
        name:
          type: string
        organization_id:
          type: string
        parent_policy_id:
          description: >-
            ParentPolicyID is set on materialized children of a
            default_spend_cap

            to the default's id. An explicit Update or a Create with the same

            matchers clears the link and takes ownership of the materialized
            row.

            Delete on the parent cascade-soft-deletes children still attached.
          anyOf:
            - type: string
            - type: 'null'
        policy_type:
          type: string
        priority:
          type: integer
        subject_matchers:
          type: array
          items:
            $ref: '#/components/schemas/gateway_policies.SubjectMatcher'
        updated_at:
          type: string
    shared.ParseErrorDetails:
      description: Structured fields describing an adapter parse failure.
      type: object
      required:
        - adapter
        - item_type
      properties:
        adapter:
          type: string
        item_type:
          type: string
        run_id:
          type: string
    gateway_policies.SpendUsage:
      type: object
      properties:
        end_time:
          description: >-
            EndTime is when a custom window closes; set only for window
            "custom".
          type: string
          format: date-time
        providers:
          items:
            type: string
          type: array
        scope:
          type: string
        spend_usd:
          description: SpendUSD is the spend recorded in this window.
          type: number
        start_time:
          description: >-
            StartTime is when a custom window opens; set only for window
            "custom".
          type: string
          format: date-time
        window:
          description: Window is the spend limit period.
          type: string
    gateway_policies.RateLimitUsage:
      type: object
      properties:
        metric:
          description: 'Metric is the counted usage dimension: requests or tokens.'
          allOf:
            - $ref: '#/components/schemas/gateway_policies.RateLimitMetric'
        value:
          description: Value is the units consumed so far in the current window.
          type: integer
        window:
          description: Window is the time window the usage is measured over.
          allOf:
            - $ref: '#/components/schemas/gateway_policies.RateLimitWindow'
    gateway_policies.SubjectMatcher:
      type: object
      properties:
        key:
          type: string
        value:
          type: string
    gateway_policies.RateLimitMetric:
      type: string
      enum:
        - requests
        - tokens
      x-enum-varnames:
        - RateLimitMetricRequests
        - RateLimitMetricTokens
    gateway_policies.RateLimitWindow:
      type: string
      enum:
        - minute
        - hour
      x-enum-varnames:
        - RateLimitWindowMinute
        - RateLimitWindowHour
  securitySchemes:
    API Key:
      type: apiKey
      in: header
      name: X-API-Key
    Bearer Auth:
      type: http
      description: >-
        Bearer tokens are used to authenticate from the UI. Must also specify
        x-tenant-id or x-organization-id (for org scoped apis).
      scheme: bearer

````
