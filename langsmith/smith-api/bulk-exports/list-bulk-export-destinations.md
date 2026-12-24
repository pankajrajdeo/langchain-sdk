---
title: "List bulk export destinations"
description: "Lists the current workspace's bulk export destinations, newest first. Credentials are never returned; credentials_keys names the ones that are set. Pass next_cursor as cursor to read the next page..."
source: "https://docs.langchain.com/langsmith/smith-api/bulk-exports/list-bulk-export-destinations"
category: "docs"
tags: [docs, langsmith, smith-api, bulk-exports, list-bulk-export-destinations]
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

# List bulk export destinations

> Lists the current workspace's bulk export destinations, newest first. Credentials are never returned; credentials_keys names the ones that are set. Pass next_cursor as cursor to read the next page, until next_cursor is null.

## OpenAPI

**/langsmith/langsmith-platform-openapi.json get /api/v2/platform/bulk-exports/destinations**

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
  /api/v2/platform/bulk-exports/destinations:
    get:
      tags:
        - bulk-exports
      summary: List bulk export destinations
      description: >-
        Lists the current workspace's bulk export destinations, newest first.
        Credentials are never returned; credentials_keys names the ones that are
        set. Pass next_cursor as cursor to read the next page, until next_cursor
        is null.
      operationId: listBulkExportDestinationsV2
      parameters:
        - description: Number of destinations per page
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
                  #/components/schemas/listing.ListBulkExportDestinationsResponse
        '400':
          description: Invalid page_size or cursor
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/shared.ProblemDetails'
        '403':
          description: >-
            Bulk exports are not enabled for the organization, or the caller
            lacks bulk-exports:read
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
    listing.ListBulkExportDestinationsResponse:
      type: object
      required:
        - items
        - next_cursor
      properties:
        items:
          description: Destinations on this page, newest first.
          type: array
          items:
            $ref: '#/components/schemas/listing.BulkExportDestination'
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
    listing.BulkExportDestination:
      type: object
      required:
        - config
        - created_at
        - credentials_keys
        - destination_type
        - display_name
        - id
        - tenant_id
        - updated_at
      properties:
        config:
          $ref: '#/components/schemas/listing.S3Config'
        created_at:
          type: string
          format: date-time
        credentials_keys:
          items:
            type: string
          type: array
        destination_type:
          type: string
          enum:
            - s3
        display_name:
          type: string
        id:
          type: string
          format: uuid
        tenant_id:
          type: string
          format: uuid
        updated_at:
          type: string
          format: date-time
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
    listing.S3Config:
      type: object
      required:
        - aws_role_arn
        - bucket_name
        - config_kwargs_s3
        - endpoint_url
        - include_bucket_in_prefix
        - prefix
        - region
        - s3_additional_kwargs
      properties:
        aws_role_arn:
          anyOf:
            - type: string
            - type: 'null'
        bucket_name:
          anyOf:
            - type: string
            - type: 'null'
        config_kwargs_s3:
          anyOf:
            - allOf:
                - $ref: '#/components/schemas/listing.BotocoreS3Config'
            - type: 'null'
        endpoint_url:
          anyOf:
            - type: string
            - type: 'null'
        include_bucket_in_prefix:
          type: boolean
        prefix:
          type: string
        region:
          anyOf:
            - type: string
            - type: 'null'
        s3_additional_kwargs:
          anyOf:
            - type: object
              additionalProperties: {}
            - type: 'null'
    listing.BotocoreS3Config:
      type: object
      required:
        - addressing_style
        - payload_signing_enabled
        - us_east_1_regional_endpoint
        - use_accelerate_endpoint
      properties:
        addressing_style:
          anyOf:
            - type: string
              enum:
                - auto
                - virtual
                - path
            - type: 'null'
        payload_signing_enabled:
          anyOf:
            - type: boolean
            - type: 'null'
        us_east_1_regional_endpoint:
          anyOf:
            - type: string
              enum:
                - regional
                - legacy
            - type: 'null'
        use_accelerate_endpoint:
          anyOf:
            - type: boolean
            - type: 'null'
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
