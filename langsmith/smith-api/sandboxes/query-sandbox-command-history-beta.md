---
title: "Query sandbox command history (Beta)"
description: "GET with body payload — no resources created. Returns the commands matching the query passed as the request payload: retained Execute API commands, newest first. Beta: these log reads may change in..."
source: "https://docs.langchain.com/langsmith/smith-api/sandboxes/query-sandbox-command-history-beta"
category: "docs"
tags: [docs, langsmith, smith-api, sandboxes, query-sandbox-command-history-beta]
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

# Query sandbox command history (Beta)

> GET with body payload — no resources created. Returns the commands matching the query passed as the request payload: retained Execute API commands, newest first. Beta: these log reads may change in incompatible ways before general availability. A cursor continues the first page's listing; even a short or empty page may return next_cursor. Continue until next_cursor is null. cursor and since are mutually exclusive. Every response carries a tail_cursor; a request with since set to it returns the commands that started or changed since, with tail_overflow when more changed than page_size; reload the first page when tail_overflow is true. History remains readable while the sandbox is stopped. Access requires the sandbox creator or sandboxes:exec. Capture and retention may be incomplete; UNKNOWN status has no known exit result.

## OpenAPI

**/langsmith/langsmith-platform-openapi.json post /api/v2/sandboxes/{sandbox_id}/commands/query**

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
  /api/v2/sandboxes/{sandbox_id}/commands/query:
    post:
      tags:
        - sandboxes
      summary: Query sandbox command history (Beta)
      description: >-
        GET with body payload — no resources created. Returns the commands
        matching the query passed as the request payload: retained Execute API
        commands, newest first. Beta: these log reads may change in incompatible
        ways before general availability. A cursor continues the first page's
        listing; even a short or empty page may return next_cursor. Continue
        until next_cursor is null. cursor and since are mutually exclusive.
        Every response carries a tail_cursor; a request with since set to it
        returns the commands that started or changed since, with tail_overflow
        when more changed than page_size; reload the first page when
        tail_overflow is true. History remains readable while the sandbox is
        stopped. Access requires the sandbox creator or sandboxes:exec. Capture
        and retention may be incomplete; UNKNOWN status has no known exit
        result.
      parameters:
        - description: Sandbox ID or name
          name: sandbox_id
          in: path
          required: true
          schema:
            type: string
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/sandboxapi.CommandHistoryQueryRequest'
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/sandboxapi.CommandHistoryQueryResponse'
        '400':
          description: >-
            Invalid query or cursor, cursor with since, or request body
            exceeding 4 KiB
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/shared.ProblemDetails'
        '403':
          description: Insufficient sandbox access
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/shared.ProblemDetails'
        '404':
          description: Sandbox not found
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/shared.ProblemDetails'
        '410':
          description: Cursor expired; restart the query
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/shared.ProblemDetails'
        '429':
          description: Command history is busy
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/shared.ProblemDetails'
        '501':
          description: Command history or search is unavailable
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/shared.ProblemDetails'
        '502':
          description: Sandbox host returned an unusable response
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/shared.ProblemDetails'
        '503':
          description: No sandbox host is available
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/shared.ProblemDetails'
        '504':
          description: Sandbox host or output search timed out
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/shared.ProblemDetails'
      security:
        - API Key: []
        - Tenant ID: []
        - Bearer Auth: []
components:
  schemas:
    sandboxapi.CommandHistoryQueryRequest:
      type: object
      properties:
        cursor:
          type: string
        filters:
          $ref: '#/components/schemas/sandboxapi.CommandHistoryFilters'
        page_size:
          description: Maximum commands per page.
          type: integer
          default: 20
          maximum: 100
          minimum: 0
        since:
          type: string
    sandboxapi.CommandHistoryQueryResponse:
      type: object
      properties:
        items:
          type: array
          items:
            $ref: '#/components/schemas/sandboxapi.CommandHistory'
        next_cursor:
          anyOf:
            - type: string
            - type: 'null'
        tail_cursor:
          type: string
        tail_overflow:
          type: boolean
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
    sandboxapi.CommandHistoryFilters:
      type: object
      properties:
        search_contains:
          type: string
        started_after:
          type: string
          format: date-time
        started_before:
          type: string
          format: date-time
        status:
          type: array
          items:
            $ref: '#/components/schemas/sandboxapi.CommandHistoryStatus'
        transport:
          type: array
          items:
            type: string
            enum:
              - HTTP
              - SSE
              - WEBSOCKET
    sandboxapi.CommandHistory:
      type: object
      properties:
        command:
          type: string
        duration_ms:
          type: integer
        exit_code:
          type: integer
        finished_at:
          type: string
          format: date-time
        id:
          type: string
        is_command_truncated:
          type: boolean
        is_pty:
          type: boolean
        match_sources:
          type: array
          items:
            $ref: '#/components/schemas/sandboxapi.CommandHistoryMatchSource'
        output_capture:
          $ref: '#/components/schemas/sandboxapi.CommandHistoryOutputCapture'
        started_at:
          type: string
          format: date-time
        status:
          $ref: '#/components/schemas/sandboxapi.CommandHistoryStatus'
        stderr_size_bytes:
          type: integer
        stderr_truncated_bytes:
          type: integer
        stdout_size_bytes:
          type: integer
        stdout_truncated_bytes:
          type: integer
        transport:
          type: string
          enum:
            - HTTP
            - SSE
            - WEBSOCKET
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
    sandboxapi.CommandHistoryStatus:
      type: string
      enum:
        - RUNNING
        - SUCCEEDED
        - FAILED
        - UNKNOWN
      x-enum-varnames:
        - CommandHistoryStatusRunning
        - CommandHistoryStatusSucceeded
        - CommandHistoryStatusFailed
        - CommandHistoryStatusUnknown
    sandboxapi.CommandHistoryMatchSource:
      type: string
      enum:
        - COMMAND
        - STDOUT
        - STDERR
      x-enum-varnames:
        - CommandHistoryMatchCommand
        - CommandHistoryMatchStdout
        - CommandHistoryMatchStderr
    sandboxapi.CommandHistoryOutputCapture:
      type: string
      enum:
        - NOT_CAPTURED
        - PARTIAL
        - COMPLETE
      x-enum-varnames:
        - CommandHistoryOutputNotCaptured
        - CommandHistoryOutputPartial
        - CommandHistoryOutputComplete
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
