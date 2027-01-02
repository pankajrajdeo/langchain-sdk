---
title: "List workspace secrets"
description: "List the current workspace's secret keys in ascending key order. Secret values are never returned. Set include_configs to include allowed hosts and header configuration. Pass next_cursor as cursor to..."
source: "https://docs.langchain.com/langsmith/smith-api/workspaces/list-workspace-secrets"
category: "docs"
tags: [docs, langsmith, smith-api, workspaces, list-workspace-secrets]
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

# List workspace secrets

> List the current workspace's secret keys in ascending key order. Secret values are never returned. Set include_configs to include allowed hosts and header configuration. Pass next_cursor as cursor to retrieve the next page, keeping include_configs unchanged. Pagination reflects the current secrets on each request, rather than a snapshot.

## OpenAPI

**/langsmith/langsmith-platform-openapi.json get /api/v2/workspaces/current/secrets**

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
  /api/v2/workspaces/current/secrets:
    get:
      tags:
        - workspaces
      summary: List workspace secrets
      description: >-
        List the current workspace's secret keys in ascending key order. Secret
        values are never returned. Set include_configs to include allowed hosts
        and header configuration. Pass next_cursor as cursor to retrieve the
        next page, keeping include_configs unchanged. Pagination reflects the
        current secrets on each request, rather than a snapshot.
      operationId: listWorkspaceSecretsV2
      parameters:
        - description: Number of secrets per page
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
        - description: Include the hosts each secret may be sent to
          name: include_configs
          in: query
          schema:
            type: boolean
            default: false
            title: Include Configs
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/workspaces.ListSecretsResponse'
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
components:
  schemas:
    workspaces.ListSecretsResponse:
      type: object
      required:
        - items
        - next_cursor
      properties:
        items:
          type: array
          items:
            $ref: '#/components/schemas/WorkspaceSecret'
        next_cursor:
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
    WorkspaceSecret:
      properties:
        key:
          type: string
          title: Key
          description: Secret name, e.g. OPENAI_API_KEY.
        configs:
          items:
            $ref: '#/components/schemas/SecretConfig'
          type: array
          title: Configs
          description: >-
            Hosts the secret may be sent to, with built-in defaults applied.
            Listed secrets include it only when include_configs is true.
      type: object
      required:
        - key
      title: WorkspaceSecret
      description: >-
        A workspace secret's key and the hosts it may be sent to. Never the
        value.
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
    SecretConfig:
      properties:
        host_pattern:
          type: string
          title: Host Pattern
          description: Exact host or a leading '*.' wildcard, e.g. 'api.openai.com'.
        header_name:
          anyOf:
            - type: string
            - type: 'null'
          title: Header Name
          description: HTTP header the secret is sent in. Null leaves it to the consumer.
        header_value_template:
          anyOf:
            - type: string
            - type: 'null'
          title: Header Value Template
          description: >-
            Header value with '{value}' replaced by the secret, e.g. 'Bearer
            {value}'. Null sends the raw secret.
        id:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
          title: Id
          description: Omitted for a built-in default.
        source:
          $ref: '#/components/schemas/SecretConfigSource'
          description: DEFAULT for a built-in provider host, CUSTOM for one an admin set.
        created_at:
          anyOf:
            - type: string
              format: date-time
            - type: 'null'
          title: Created At
          description: Omitted for a built-in default.
        updated_at:
          anyOf:
            - type: string
              format: date-time
            - type: 'null'
          title: Updated At
          description: Omitted for a built-in default.
      type: object
      required:
        - host_pattern
        - source
      title: SecretConfig
    SecretConfigSource:
      type: string
      enum:
        - DEFAULT
        - CUSTOM
      title: SecretConfigSource
      description: Whether a secret config comes from the built-in catalog or an admin.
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

````
