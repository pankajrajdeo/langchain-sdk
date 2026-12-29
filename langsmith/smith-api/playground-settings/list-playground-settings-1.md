---
title: "List playground settings"
description: "List the saved model configurations (playground settings) the caller can use, in ascending creation order: the current workspace's and its organization's, or only one of them with scope. With an..."
source: "https://docs.langchain.com/langsmith/smith-api/playground-settings/list-playground-settings-1"
category: "docs"
tags: [docs, langsmith, smith-api, playground-settings, list-playground-settings-1]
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

# List playground settings

> List the saved model configurations (playground settings) the caller can use, in ascending creation order: the current workspace's and its organization's, or only one of them with scope. With an X-Tenant-Id header this requires prompts:read in the workspace. Without one, only scope=organization is allowed, and it requires organization:read. OAuth client secrets are always masked, and OAuth header values are masked for callers without permission to manage model configurations. Simple configurations are returned as LangChain constructors. Pass next_cursor as cursor to get the next page, keeping scope unchanged. Each page reflects the current settings rather than a snapshot.

## OpenAPI

**/langsmith/langsmith-platform-openapi.json get /api/v2/playground-settings**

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
  /api/v2/playground-settings:
    get:
      tags:
        - playground-settings
      summary: List playground settings
      description: >-
        List the saved model configurations (playground settings) the caller can
        use, in ascending creation order: the current workspace's and its
        organization's, or only one of them with scope. With an X-Tenant-Id
        header this requires prompts:read in the workspace. Without one, only
        scope=organization is allowed, and it requires organization:read. OAuth
        client secrets are always masked, and OAuth header values are masked for
        callers without permission to manage model configurations. Simple
        configurations are returned as LangChain constructors. Pass next_cursor
        as cursor to get the next page, keeping scope unchanged. Each page
        reflects the current settings rather than a snapshot.
      operationId: listPlaygroundSettingsV2
      parameters:
        - description: >-
            Only list settings of this scope: workspace for the current
            workspace's, organization for those shared with every workspace in
            the organization. Omit to list both.
          name: scope
          in: query
          schema:
            type: string
            enum:
              - workspace
              - organization
            title: Scope
        - description: Number of settings per page
          name: page_size
          in: query
          schema:
            type: integer
            maximum: 100
            minimum: 1
            title: Page Size
            default: 20
        - description: Opaque cursor from a previous response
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
                $ref: '#/components/schemas/ListPlaygroundSettingsResponse'
        '400':
          description: invalid query parameters or cursor
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/shared.ProblemDetails'
        '403':
          description: forbidden
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/shared.ProblemDetails'
      security:
        - API Key: []
          Tenant ID: []
        - Bearer Auth: []
          Tenant ID: []
        - API Key: []
          Organization ID: []
        - Bearer Auth: []
          Organization ID: []
components:
  schemas:
    ListPlaygroundSettingsResponse:
      type: object
      required:
        - items
        - next_cursor
      properties:
        items:
          description: >-
            Playground settings in ascending creation order, as the v1 list
            returns them.
          type: array
          items:
            $ref: '#/components/schemas/PlaygroundSettingsResponse'
        next_cursor:
          description: Cursor for the next page, or null on the last page.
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
    PlaygroundSettingsResponse:
      properties:
        id:
          type: string
          format: uuid
          title: Id
        settings:
          additionalProperties: true
          type: object
          title: Settings
        options:
          anyOf:
            - $ref: '#/components/schemas/PlaygroundSavedOptions'
            - type: 'null'
        name:
          anyOf:
            - type: string
            - type: 'null'
          title: Name
        organization_id:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
          title: Organization Id
        created_at:
          type: string
          format: date-time
          title: Created At
        updated_at:
          type: string
          format: date-time
          title: Updated At
        description:
          anyOf:
            - type: string
            - type: 'null'
          title: Description
        settings_type:
          type: string
          enum:
            - complex
            - simple
          title: Settings Type
          default: complex
        created_by_ls_user_id:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
          title: Created By Ls User Id
        updated_by_ls_user_id:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
          title: Updated By Ls User Id
        available_in_playground:
          type: boolean
          title: Available In Playground
          default: true
        available_in_evaluators:
          type: boolean
          title: Available In Evaluators
          default: true
        available_in_agent_builder:
          type: boolean
          title: Available In Agent Builder
          default: false
        available_in_polly:
          type: boolean
          title: Available In Polly
          default: false
        available_in_insights_heavy:
          type: boolean
          title: Available In Insights Heavy
          default: false
        available_in_insights_light:
          type: boolean
          title: Available In Insights Light
          default: false
        oauth_enabled:
          anyOf:
            - type: boolean
            - type: 'null'
          title: Oauth Enabled
        oauth_token_url:
          anyOf:
            - type: string
            - type: 'null'
          title: Oauth Token Url
        oauth_client_id:
          anyOf:
            - type: string
            - type: 'null'
          title: Oauth Client Id
        oauth_client_secret:
          anyOf:
            - type: string
            - type: 'null'
          title: Oauth Client Secret
        oauth_token_endpoint_auth_method:
          anyOf:
            - type: string
              enum:
                - client_secret_basic
                - client_secret_post
            - type: 'null'
          title: Oauth Token Endpoint Auth Method
        oauth_params:
          anyOf:
            - additionalProperties:
                items:
                  type: string
                type: array
              type: object
            - type: 'null'
          title: Oauth Params
        oauth_headers:
          anyOf:
            - additionalProperties:
                items:
                  type: string
                type: array
              type: object
            - type: 'null'
          title: Oauth Headers
      type: object
      required:
        - id
        - settings
        - created_at
        - updated_at
      title: PlaygroundSettingsResponse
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
    PlaygroundSavedOptions:
      properties:
        requests_per_second:
          anyOf:
            - type: integer
            - type: 'null'
          title: Requests Per Second
      type: object
      title: PlaygroundSavedOptions
  securitySchemes:
    API Key:
      type: apiKey
      in: header
      name: X-API-Key
    Tenant ID:
      type: apiKey
      in: header
      name: X-Tenant-Id
    Bearer Auth:
      type: http
      description: >-
        Bearer tokens are used to authenticate from the UI. Must also specify
        x-tenant-id or x-organization-id (for org scoped apis).
      scheme: bearer
    Organization ID:
      type: apiKey
      in: header
      name: X-Organization-Id

````
