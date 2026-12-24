---
title: "Get sandbox command output (Beta)"
description: "Beta: these log reads may change in incompatible ways before general availability. Return retained stdout and stderr with timing spans, continuing from an opaque byte-position cursor. Each stream's..."
source: "https://docs.langchain.com/langsmith/smith-api/sandboxes/get-sandbox-command-output-beta"
category: "docs"
tags: [docs, langsmith, smith-api, sandboxes, get-sandbox-command-output-beta]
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

# Get sandbox command output (Beta)

> Beta: these log reads may change in incompatible ways before general availability. Return retained stdout and stderr with timing spans, continuing from an opaque byte-position cursor. Each stream's data is base64-encoded arbitrary bytes; offsets and sizes refer to decoded bytes. Events describe spans within those bytes, with optional observation timestamps in Unix microseconds. A truncated stream may skip bytes. is_eof describes the current captured output, not command completion; more output may arrive later. Output remains readable while the sandbox is stopped. Access requires the sandbox creator or sandboxes:exec.

## OpenAPI

**/langsmith/langsmith-platform-openapi.json get /api/v2/sandboxes/{sandbox_id}/commands/{command_id}/output**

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
  /api/v2/sandboxes/{sandbox_id}/commands/{command_id}/output:
    get:
      tags:
        - sandboxes
      summary: Get sandbox command output (Beta)
      description: >-
        Beta: these log reads may change in incompatible ways before general
        availability. Return retained stdout and stderr with timing spans,
        continuing from an opaque byte-position cursor. Each stream's data is
        base64-encoded arbitrary bytes; offsets and sizes refer to decoded
        bytes. Events describe spans within those bytes, with optional
        observation timestamps in Unix microseconds. A truncated stream may skip
        bytes. is_eof describes the current captured output, not command
        completion; more output may arrive later. Output remains readable while
        the sandbox is stopped. Access requires the sandbox creator or
        sandboxes:exec.
      parameters:
        - description: Sandbox ID or name
          name: sandbox_id
          in: path
          required: true
          schema:
            type: string
        - description: Command ID
          name: command_id
          in: path
          required: true
          schema:
            type: string
        - description: Output continuation cursor; omit to start at the beginning
          name: cursor
          in: query
          schema:
            type: string
            title: Cursor
        - description: Maximum bytes returned per stream
          name: max_bytes_per_stream
          in: query
          schema:
            type: integer
            title: Max Bytes Per Stream
        - description: Maximum timing spans per stream
          name: max_events_per_stream
          in: query
          schema:
            type: integer
            title: Max Events Per Stream
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/sandboxapi.CommandHistoryOutputResponse'
        '400':
          description: Invalid command ID or output parameters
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
          description: Sandbox or command not found
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/shared.ProblemDetails'
        '501':
          description: Command history is unavailable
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
          description: Sandbox host request timed out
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
    sandboxapi.CommandHistoryOutputResponse:
      type: object
      properties:
        command_id:
          type: string
        cursor:
          type: string
        stderr:
          $ref: '#/components/schemas/sandboxapi.CommandHistoryOutputChunk'
        stdout:
          $ref: '#/components/schemas/sandboxapi.CommandHistoryOutputChunk'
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
    sandboxapi.CommandHistoryOutputChunk:
      type: object
      properties:
        data:
          type: string
          format: byte
        data_offset_bytes:
          type: integer
        events:
          type: array
          items:
            $ref: '#/components/schemas/sandboxapi.CommandHistoryOutputEvent'
        is_eof:
          type: boolean
        is_truncated:
          type: boolean
        next_offset_bytes:
          type: integer
        requested_offset_bytes:
          type: integer
        total_size_bytes:
          type: integer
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
    sandboxapi.CommandHistoryOutputEvent:
      type: object
      properties:
        data_offset_bytes:
          type: integer
        size_bytes:
          type: integer
        stream:
          $ref: '#/components/schemas/sandboxapi.CommandHistoryOutputStream'
        timestamp_micros:
          type: integer
    sandboxapi.CommandHistoryOutputStream:
      type: string
      enum:
        - STDOUT
        - STDERR
      x-enum-varnames:
        - CommandHistoryOutputStreamStdout
        - CommandHistoryOutputStreamStderr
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
