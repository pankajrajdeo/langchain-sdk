---
title: "List a bulk export's runs"
description: "Lists the runs of one bulk export in the order of their partitions, by start_time. A run exports one partition of the export's time range. Pass next_cursor as cursor to read the next page, until..."
source: "https://docs.langchain.com/langsmith/smith-api/bulk-exports/list-a-bulk-exports-runs"
category: "docs"
tags: [docs, langsmith, smith-api, bulk-exports, list-a-bulk-exports-runs]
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

# List a bulk export's runs

> Lists the runs of one bulk export in the order of their partitions, by start_time. A run exports one partition of the export's time range. Pass next_cursor as cursor to read the next page, until next_cursor is null.

## OpenAPI

**/langsmith/langsmith-platform-openapi.json get /api/v2/platform/bulk-exports/{bulk_export_id}/runs**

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
  /api/v2/platform/bulk-exports/{bulk_export_id}/runs:
    get:
      tags:
        - bulk-exports
      summary: List a bulk export's runs
      description: >-
        Lists the runs of one bulk export in the order of their partitions, by
        start_time. A run exports one partition of the export's time range. Pass
        next_cursor as cursor to read the next page, until next_cursor is null.
      operationId: listBulkExportRunsV2
      parameters:
        - description: Bulk export ID
          name: bulk_export_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
        - description: Number of runs per page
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
                $ref: '#/components/schemas/listing.ListBulkExportRunsResponse'
        '400':
          description: Invalid bulk_export_id, page_size or cursor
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
        '404':
          description: No bulk export with this ID in the workspace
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
    listing.ListBulkExportRunsResponse:
      type: object
      required:
        - items
        - next_cursor
      properties:
        items:
          description: Runs on this page, oldest first.
          type: array
          items:
            $ref: '#/components/schemas/listing.BulkExportRun'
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
    listing.BulkExportRun:
      type: object
      required:
        - bulk_export_id
        - created_at
        - end_time
        - errors
        - finished_at
        - id
        - metadata
        - retry_number
        - session_id
        - start_time
        - status
        - updated_at
      properties:
        bulk_export_id:
          type: string
          format: uuid
        created_at:
          type: string
          format: date-time
        end_time:
          anyOf:
            - type: string
              format: date-time
            - type: 'null'
        errors:
          anyOf:
            - type: object
            - type: 'null'
        finished_at:
          anyOf:
            - type: string
              format: date-time
            - type: 'null'
        id:
          type: string
          format: uuid
        metadata:
          $ref: '#/components/schemas/listing.RunMetadata'
        retry_number:
          type: integer
        session_id:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
        start_time:
          type: string
          format: date-time
        status:
          type: string
          enum:
            - Cancelled
            - Completed
            - Created
            - Failed
            - TimedOut
            - Running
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
    listing.RunMetadata:
      type: object
      required:
        - execution_backend
        - prefix
        - result
      properties:
        end_time:
          type: string
          format: date-time
        execution_backend:
          anyOf:
            - type: string
              enum:
                - clickhouse
                - smithdb
            - type: 'null'
        prefix:
          type: string
        result:
          anyOf:
            - allOf:
                - $ref: '#/components/schemas/listing.RunProgress'
            - type: 'null'
        start_time:
          type: string
          format: date-time
    listing.RunProgress:
      type: object
      required:
        - export_path
        - exported_files
        - latest_cursor
        - pending_upload
        - rows_written
      properties:
        export_path:
          type: string
        exported_files:
          items:
            type: string
          type: array
        latest_cursor:
          anyOf:
            - type: string
            - type: 'null'
        pending_upload:
          anyOf:
            - allOf:
                - $ref: '#/components/schemas/listing.PendingUpload'
            - type: 'null'
        rows_written:
          type: integer
    listing.PendingUpload:
      type: object
      required:
        - file_path
        - rows_count
        - target_cursor
      properties:
        file_path:
          type: string
        rows_count:
          type: integer
        target_cursor:
          anyOf:
            - type: string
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
