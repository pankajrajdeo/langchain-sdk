---
title: "Start a detached sandbox command"
description: "Start a non-blocking detached command inside a sandbox and return immediately with its command ID and PID. Output is captured to command history without pausing when no stream client is attached. Set..."
source: "https://docs.langchain.com/langsmith/smith-api/sandboxes/start-a-detached-sandbox-command"
category: "docs"
tags: [docs, langsmith, smith-api, sandboxes, start-a-detached-sandbox-command]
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

# Start a detached sandbox command

> Start a non-blocking detached command inside a sandbox and return immediately with its command ID and PID. Output is captured to command history without pausing when no stream client is attached. Set keep_alive=true (with timeout_seconds between 1 and 86400) to hold the sandbox's idle timeout while the command runs; keep_alive defaults to false. When on_exit is provided, LangSmith POSTs a signed command.exited webhook (with X-LangSmith-Signature-JWT, verifiable via SandboxTokenVerifier) when the command finishes or if the sandbox stops before completion. Inspect status and output with GET /commands/{command_id} and GET /commands/{command_id}/output, or terminate with POST /execute/stream/kill.

## OpenAPI

**/langsmith/langsmith-platform-openapi.json post /api/v2/sandboxes/{sandbox_id}/commands**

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
  /api/v2/sandboxes/{sandbox_id}/commands:
    post:
      tags:
        - sandboxes
      summary: Start a detached sandbox command
      description: >-
        Start a non-blocking detached command inside a sandbox and return
        immediately with its command ID and PID. Output is captured to command
        history without pausing when no stream client is attached. Set
        keep_alive=true (with timeout_seconds between 1 and 86400) to hold the
        sandbox's idle timeout while the command runs; keep_alive defaults to
        false. When on_exit is provided, LangSmith POSTs a signed command.exited
        webhook (with X-LangSmith-Signature-JWT, verifiable via
        SandboxTokenVerifier) when the command finishes or if the sandbox stops
        before completion. Inspect status and output with GET
        /commands/{command_id} and GET /commands/{command_id}/output, or
        terminate with POST /execute/stream/kill.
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
              $ref: '#/components/schemas/sandboxes.StartCommandRequest'
      responses:
        '202':
          description: Accepted
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/sandboxes.StartCommandResponse'
        '400':
          description: Invalid request body, command, command_id, or on_exit webhook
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
        '409':
          description: Sandbox is locked or host does not support command exit webhooks
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/shared.ProblemDetails'
        '413':
          description: Request body exceeds maximum size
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
          description: Sandbox or host is temporarily unavailable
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
    sandboxes.StartCommandRequest:
      type: object
      required:
        - command
      properties:
        command:
          description: >-
            Command accepts either a shell command string or an argv string
            array.
          type: array
          items:
            type: string
        command_id:
          description: >-
            CommandID optionally sets a client-chosen command identifier.
            Passing an

            already-running or recently finished command_id returns that command

            without starting a second process. A UUIDv7 is generated when
            omitted.
          type: string
        keep_alive:
          description: >-
            KeepAlive prevents the sandbox from idle-stopping while this command
            is

            running. Defaults to false (opt-in) and requires timeout_seconds
            between

            1 and 86400 (24 hours) so a hung command cannot keep a sandbox awake

            indefinitely.
          type: boolean
        on_exit:
          description: >-
            OnExit configures an HTTPS webhook notified when this command exits
            or

            when the sandbox stops before an exit code is observed.
          allOf:
            - $ref: '#/components/schemas/sandboxes.CommandExitWebhook'
        run_config:
          description: >-
            RunConfig overrides user, working directory, and environment
            variables

            for this command only.
          allOf:
            - $ref: '#/components/schemas/sandboxapi.RunConfig'
        shell:
          description: Shell overrides the default shell when command is a shell string.
          type: string
        stdin:
          description: >-
            Stdin is written to the process as it spawns (base64-encoded on the
            wire),

            after which stdin is closed.
          type: string
          format: byte
        timeout_seconds:
          description: >-
            TimeoutSeconds bounds wall-clock execution time in seconds (0 means
            no

            timeout). Required (1-86400 seconds) when keep_alive is true.
          type: integer
    sandboxes.StartCommandResponse:
      type: object
      required:
        - command_id
        - created
        - pid
        - started_at
        - status
      properties:
        command_id:
          description: CommandID uniquely identifies the command within the sandbox.
          type: string
        created:
          description: >-
            Created is true when a new process was started and false when an
            existing

            command_id was matched.
          type: boolean
        exit_code:
          description: ExitCode is set when the command has already exited.
          type: integer
        pid:
          description: PID is the process ID inside the sandbox.
          type: integer
        started_at:
          description: StartedAt is when the command started.
          type: string
          format: date-time
        status:
          description: Status is RUNNING, SUCCEEDED, or FAILED.
          allOf:
            - $ref: '#/components/schemas/sandboxapi.CommandHistoryStatus'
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
    sandboxes.CommandExitWebhook:
      type: object
      required:
        - url
      properties:
        headers:
          description: >-
            Headers are optional static HTTP headers sent on the webhook
            request.

            Reserved headers (Content-Type, Host, Content-Length,
            Transfer-Encoding,

            and X-LangSmith-Signature-JWT) are rejected.
          type: object
          additionalProperties:
            type: string
        metadata:
          description: >-
            Metadata is an optional JSON object echoed back in the webhook
            payload

            for caller correlation (at most 4 KiB JSON-encoded).
          type: object
          additionalProperties: {}
        url:
          description: >-
            URL is the HTTPS endpoint receiving the signed exit notification
            POST.
          type: string
    sandboxapi.RunConfig:
      type: object
      properties:
        env_vars:
          type: object
          additionalProperties:
            type: string
        user:
          type: string
        work_dir:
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
