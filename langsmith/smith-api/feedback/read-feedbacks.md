---
title: "Read feedbacks"
description: "List feedback, newest first."
source: "https://docs.langchain.com/langsmith/smith-api/feedback/read-feedbacks"
category: "docs"
tags: [docs, langsmith, smith-api, feedback, read-feedbacks]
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

# Read feedbacks

> List feedback, newest first.

At least one of run, key, or session is required.

## OpenAPI

**/langsmith/langsmith-platform-openapi.json get /api/v1/feedback**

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
  /api/v1/feedback:
    get:
      tags:
        - feedback
      summary: Read feedbacks
      description: |-
        List feedback, newest first.

        At least one of run, key, or session is required.
      operationId: read_feedbacks_api_v1_feedback_get
      parameters:
        - name: run
          in: query
          required: false
          schema:
            anyOf:
              - items:
                  type: string
                  format: uuid
                type: array
              - type: string
                format: uuid
              - type: 'null'
            description: Only feedback on these run IDs.
            title: Run
          description: Only feedback on these run IDs.
        - name: key
          in: query
          required: false
          schema:
            anyOf:
              - items:
                  type: string
                type: array
              - type: 'null'
            description: Only feedback with these keys.
            title: Key
          description: Only feedback with these keys.
        - name: session
          in: query
          required: false
          schema:
            anyOf:
              - items:
                  type: string
                  format: uuid
                type: array
              - type: string
                format: uuid
              - type: 'null'
            description: Only feedback in these tracing project (session) IDs.
            title: Session
          description: Only feedback in these tracing project (session) IDs.
        - name: source
          in: query
          required: false
          schema:
            anyOf:
              - type: array
                items:
                  $ref: '#/components/schemas/SourceType'
              - type: 'null'
            description: >-
              Only feedback from these source types: api, model, app, or
              auto_eval.
            title: Source
          description: >-
            Only feedback from these source types: api, model, app, or
            auto_eval.
        - name: limit
          in: query
          required: false
          schema:
            type: integer
            maximum: 100
            minimum: 1
            description: The maximum number of feedback to return, 1 to 100.
            default: 100
            title: Limit
          description: The maximum number of feedback to return, 1 to 100.
        - name: offset
          in: query
          required: false
          schema:
            type: integer
            minimum: 0
            description: The number of feedback to skip, for paging.
            default: 0
            title: Offset
          description: The number of feedback to skip, for paging.
        - name: user
          in: query
          required: false
          schema:
            anyOf:
              - items:
                  type: string
                  format: uuid
                type: array
              - type: 'null'
            description: Only feedback written by these user IDs.
            title: User
          description: Only feedback written by these user IDs.
        - name: has_comment
          in: query
          required: false
          schema:
            anyOf:
              - type: boolean
              - type: 'null'
            description: >-
              true returns only feedback with a non-empty comment; false only
              feedback without one.
            title: Has Comment
          description: >-
            true returns only feedback with a non-empty comment; false only
            feedback without one.
        - name: has_score
          in: query
          required: false
          schema:
            anyOf:
              - type: boolean
              - type: 'null'
            description: >-
              true returns only feedback with a score; false only feedback
              without one.
            title: Has Score
          description: >-
            true returns only feedback with a score; false only feedback without
            one.
        - name: level
          in: query
          required: false
          schema:
            anyOf:
              - $ref: '#/components/schemas/FeedbackLevel'
              - type: 'null'
            description: >-
              run returns only feedback on a run; session returns only feedback
              on a whole tracing project, and requires session.
            title: Level
          description: >-
            run returns only feedback on a run; session returns only feedback on
            a whole tracing project, and requires session.
        - name: max_created_at
          in: query
          required: false
          schema:
            anyOf:
              - type: string
                format: date-time
              - type: 'null'
            description: Only feedback created at or before this ISO 8601 time.
            title: Max Created At
          description: Only feedback created at or before this ISO 8601 time.
        - name: min_created_at
          in: query
          required: false
          schema:
            anyOf:
              - type: string
                format: date-time
              - type: 'null'
            description: Only feedback created at or after this ISO 8601 time.
            title: Min Created At
          description: Only feedback created at or after this ISO 8601 time.
        - name: feedback_thread_id
          in: query
          required: false
          schema:
            anyOf:
              - type: string
              - type: 'null'
            description: >-
              Only feedback on this thread. Requires exactly one session and
              cannot be combined with run.
            title: Feedback Thread Id
          description: >-
            Only feedback on this thread. Requires exactly one session and
            cannot be combined with run.
        - name: include_user_names
          in: query
          required: false
          schema:
            anyOf:
              - type: boolean
              - type: 'null'
            description: Whether to add the author's name to each feedback's source.
            title: Include User Names
          description: Whether to add the author's name to each feedback's source.
        - name: comparative_experiment_id
          in: query
          required: false
          schema:
            anyOf:
              - type: string
                format: uuid
              - type: 'null'
            description: Only feedback written for this comparative (pairwise) experiment.
            title: Comparative Experiment Id
          description: Only feedback written for this comparative (pairwise) experiment.
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/FeedbackSchema'
                title: Response Read Feedbacks Api V1 Feedback Get
        '422':
          description: Validation Error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/HTTPValidationError'
      security:
        - API Key: []
        - Tenant ID: []
        - Bearer Auth: []
components:
  schemas:
    SourceType:
      type: string
      enum:
        - api
        - model
        - app
        - auto_eval
      title: SourceType
      description: Enum for feedback source types.
    FeedbackLevel:
      type: string
      enum:
        - run
        - session
      title: FeedbackLevel
      description: >-
        Feedback level: run for feedback on a run, session for feedback on a
        whole tracing project (session level requires a session filter).
    FeedbackSchema:
      properties:
        created_at:
          type: string
          format: date-time
          title: Created At
          description: >-
            When the feedback was created, as an ISO 8601 timestamp. Defaults to
            now.
        modified_at:
          type: string
          format: date-time
          title: Modified At
          description: >-
            When the feedback was last modified, as an ISO 8601 timestamp.
            Defaults to now.
        key:
          type: string
          title: Key
          description: >-
            The feedback key: the metric, tag, or aspect being scored, for
            example correctness.
        score:
          anyOf:
            - type: number
            - type: integer
            - type: boolean
            - type: 'null'
          title: Score
          description: >-
            The numeric or boolean score. Numbers must be between -99999.9999
            and 99999.9999 with at most 4 decimal places.
        value:
          anyOf:
            - type: number
            - type: integer
            - type: boolean
            - type: string
            - additionalProperties: true
              type: object
            - type: 'null'
          title: Value
          description: >-
            A non-numeric value, such as a category label or a JSON object.
            Dropped if it exceeds the feedback size limit.
        comment:
          anyOf:
            - type: string
            - type: 'null'
          title: Comment
          description: >-
            A free-text comment explaining the feedback. Truncated at the
            feedback size limit.
        correction:
          anyOf:
            - additionalProperties: true
              type: object
            - type: string
            - type: 'null'
          title: Correction
          description: >-
            The corrected output for the run, as a string or a JSON object.
            Dropped if it exceeds the feedback size limit.
        feedback_group_id:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
          title: Feedback Group Id
          description: >-
            Groups feedback written together, such as one comparison in a
            pairwise experiment.
        comparative_experiment_id:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
          title: Comparative Experiment Id
          description: >-
            The ID of the comparative (pairwise) experiment this feedback was
            written for.
        run_id:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
          title: Run Id
          description: >-
            The ID of the run the feedback is about. Omit it for feedback on a
            whole tracing project or a thread.
        session_id:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
          title: Session Id
          description: The ID of the tracing project (session) the feedback belongs to.
        id:
          type: string
          format: uuid
          title: Id
        trace_id:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
          title: Trace Id
        start_time:
          anyOf:
            - type: string
              format: date-time
            - type: 'null'
          title: Start Time
        is_root:
          type: boolean
          title: Is Root
          default: false
        feedback_source:
          anyOf:
            - $ref: '#/components/schemas/FeedbackSource'
            - type: 'null'
        extra:
          anyOf:
            - additionalProperties: true
              type: object
            - type: 'null'
          title: Extra
        feedback_thread_id:
          anyOf:
            - type: string
            - type: 'null'
          title: Feedback Thread Id
      type: object
      required:
        - key
        - id
      title: FeedbackSchema
      description: Schema for getting feedback.
    HTTPValidationError:
      properties:
        detail:
          items:
            type: string
          type: array
          title: Detail
      type: object
      title: HTTPValidationError
    FeedbackSource:
      properties:
        type:
          anyOf:
            - type: string
            - type: 'null'
          title: Type
        metadata:
          anyOf:
            - additionalProperties: true
              type: object
            - type: 'null'
          title: Metadata
        user_id:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
          title: User Id
        ls_user_id:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
          title: Ls User Id
        user_name:
          anyOf:
            - type: string
            - type: 'null'
          title: User Name
      type: object
      title: FeedbackSource
      description: The feedback source loaded from the database.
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
