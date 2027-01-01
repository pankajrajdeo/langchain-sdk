---
title: "List alert rules"
description: "Lists the workspace's alert rules, newest first, each with its actions. Only rules on tracing projects the caller can read are listed. Page with page_size and cursor: pass next_cursor from the..."
source: "https://docs.langchain.com/langsmith/smith-api/alert_rules/list-alert-rules"
category: "docs"
tags: [docs, langsmith, smith-api, alert_rules, list-alert-rules]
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

# List alert rules

> Lists the workspace's alert rules, newest first, each with its actions. Only rules on tracing projects the caller can read are listed.
Page with page_size and cursor: pass next_cursor from the previous response as cursor, until next_cursor is null.
The limit and offset parameters are still accepted but cannot be combined with page_size or cursor.

## OpenAPI

**/langsmith/langsmith-platform-openapi.json get /api/v1/platform/alerts**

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
  /api/v1/platform/alerts:
    get:
      tags:
        - alert_rules
      summary: List alert rules
      description: >-
        Lists the workspace's alert rules, newest first, each with its actions.
        Only rules on tracing projects the caller can read are listed.

        Page with page_size and cursor: pass next_cursor from the previous
        response as cursor, until next_cursor is null.

        The limit and offset parameters are still accepted but cannot be
        combined with page_size or cursor.
      parameters:
        - description: >-
            Only rules with an action for any of these targets: slack, webhook,
            pagerduty or dynatrace.
          name: action_target
          in: query
          style: form
          explode: true
          schema:
            items:
              type: string
            type: array
            title: Action Target
        - description: >-
            The next_cursor value from the previous page. Omit it for the first
            page. Cannot be combined

            with limit or offset.
          name: cursor
          in: query
          schema:
            type: string
            title: Cursor
        - description: Only rules with at least one suspended action.
          name: has_suspended_actions
          in: query
          schema:
            type: boolean
            title: Has Suspended Actions
        - description: >-
            Maximum number of rules to return, from 1 to 100. Deprecated: use
            page_size and cursor.
          name: limit
          in: query
          deprecated: true
          schema:
            type: integer
            maximum: 100
            minimum: 1
            default: 20
            title: Limit
        - description: Only rules whose name or description contains this text.
          name: name_contains
          in: query
          schema:
            type: string
            title: Name Contains
        - description: 'Number of rules to skip. Deprecated: use page_size and cursor.'
          name: offset
          in: query
          deprecated: true
          schema:
            type: integer
            minimum: 0
            title: Offset
            default: 0
        - description: >-
            Maximum number of rules per page, from 1 to 100. Cannot be combined
            with limit or offset.
          name: page_size
          in: query
          schema:
            type: integer
            maximum: 100
            minimum: 1
            title: Page Size
            default: 20
        - description: Only rules on these tracing project IDs.
          name: session_id
          in: query
          style: form
          explode: true
          schema:
            items:
              type: string
            type: array
            title: Session Id
        - description: Only rules on projects with any of these tag value IDs.
          name: tag_value_id
          in: query
          style: form
          explode: true
          schema:
            items:
              type: string
            type: array
            title: Tag Value Id
      responses:
        '200':
          description: Alert rules
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/alerts.ListAlertRulesResponse'
        '400':
          description: Bad request
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/shared.ProblemDetails'
        '403':
          description: Forbidden
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/shared.ProblemDetails'
        '500':
          description: Internal server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/shared.ProblemDetails'
      security:
        - API Key: []
        - Tenant ID: []
        - Bearer Auth: []
components:
  schemas:
    alerts.ListAlertRulesResponse:
      type: object
      required:
        - items
        - next_cursor
      properties:
        items:
          description: Alert rules on this page, newest first, each with its actions.
          type: array
          items:
            $ref: '#/components/schemas/alerts.AlertRuleResponse'
        next_cursor:
          description: The cursor for the next page, or null after the last page.
          anyOf:
            - type: string
            - type: 'null'
        session_alert_rules:
          description: 'The same rules as items. Deprecated: use items.'
          type: array
          items:
            $ref: '#/components/schemas/alerts.AlertRuleResponse'
          deprecated: true
        total:
          description: >-
            Number of rules matching the filters across all pages. Deprecated:
            page with next_cursor instead.
          type: integer
          deprecated: true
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
    alerts.AlertRuleResponse:
      type: object
      properties:
        actions:
          description: Notifications the rule sends when it fires.
          type: array
          items:
            $ref: '#/components/schemas/alerts.AlertAction'
        rule:
          $ref: '#/components/schemas/alerts.AlertRule'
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
    alerts.AlertAction:
      type: object
      required:
        - config
        - target
      properties:
        alert_rule_id:
          description: >-
            ID of the alert rule the action belongs to. Ignored on create and
            update.
          type: string
        config:
          description: >-
            Settings for the target, as a JSON-encoded string such as "{\"url\":
            \"https://example.com\"}". slack: team_id and channel_id; the
            organization needs the LangSmith Slack app installed, and private
            channels need the app invited. webhook: url, optional headers and
            body (JSON objects merged into the request) and project_name.
            pagerduty: integration_key or secret_name (a workspace secret), and
            severity (info, warning, error or critical). dynatrace:
            deployment_type (cloud or managed), environment_url, api_token or
            secret_name, and payload (a JSON string with eventType and title).
          type: string
        created_at:
          description: When the action was created.
          type: string
        id:
          description: >-
            ID of the action. On update, resend an existing action's ID to keep
            it; actions without an ID are created.
          type: string
        is_suspended:
          description: >-
            Whether sending is paused because the destination rejected a
            delivery or a secret's allowed hosts don't match. Saving the rule
            clears it.
          type: boolean
        suspended_at:
          description: When the action was suspended.
          type: string
        suspended_reason:
          description: Why the action was suspended.
          type: string
        suspended_status_code:
          description: HTTP status the destination returned when the action was suspended.
          type: integer
        target:
          description: 'Where the notification goes: slack, webhook, pagerduty or dynatrace.'
          type: string
          enum:
            - pagerduty
            - webhook
            - dynatrace
            - slack
        updated_at:
          description: When the action was last changed.
          type: string
    alerts.AlertRule:
      type: object
      required:
        - aggregation
        - attribute
        - description
        - name
        - operator
        - type
        - window_minutes
      properties:
        aggregation:
          description: >-
            How runs in the window are combined: avg (run_latency,
            feedback_score), sum (counts), or pct (counts as a percentage of the
            runs matching denominator_filter).
          type: string
          enum:
            - avg
            - sum
            - pct
        attribute:
          description: >-
            Metric to watch: run_count (matching runs), error_count (matching
            runs with status error), run_latency (seconds), feedback_score
            (score of the feedback key named in filter), or total_cost (cost of
            every LLM run in the project; filter is ignored). latency is a
            legacy value that is never evaluated; use run_latency.
          type: string
          enum:
            - latency
            - error_count
            - feedback_score
            - run_latency
            - run_count
            - total_cost
        backfill_status:
          description: >-
            Status of the history backfill for this rule. A completed backfill
            may still leave the rule waiting for history.
          type: string
          enum:
            - pending
            - running
            - completed
            - failed
        created_at:
          description: When the rule was created.
          type: string
        denominator_filter:
          description: >-
            For pct aggregation, the filter for the runs the metric is divided
            by, for example eq(is_root, true). Not scoped to errors.
          type: string
        description:
          description: >-
            Description of the alert rule. Required. Slack notifications show it
            below the metric details.
          type: string
        filter:
          description: >-
            Run filter in LangSmith filter syntax, for example eq(is_root,
            true). error_count rules always add status error to it. For
            feedback_score, name the key with eq(feedback_key, "correctness").
            Empty matches every run in the project.
          type: string
        history_ready_at:
          description: >-
            First scheduled time at which a change rule has enough history to
            evaluate.
          type: string
        history_started_at:
          description: >-
            When the rule began collecting the data it is evaluated on. Edits
            that

            change what is counted move it forward.
          type: string
        id:
          description: >-
            ID of the alert rule. Ignored on create. On update it must match the
            alert_rule_id in the path.
          type: string
        muted_until:
          description: >-
            When a timed mute ends. Absent for an indefinite mute or an active
            rule.
          type: string
        name:
          description: Name of the alert rule, shown in notifications.
          type: string
        operator:
          description: 'Comparison with the threshold: gte, lte, gt or lt.'
          type: string
          enum:
            - gte
            - lte
            - gt
            - lt
        session_id:
          description: ID of the tracing project the rule watches.
          type: string
        session_name:
          description: Name of the tracing project the rule watches.
          type: string
        status:
          description: >-
            Whether the rule is active or muted. A muted rule is evaluated but
            sends no notifications.
          type: string
          enum:
            - active
            - muted
        threshold:
          description: >-
            Value the aggregated metric is compared with. Required for threshold
            rules.
          type: number
        threshold_multiplier:
          description: >-
            For change rules, the ratio of the current window to the baseline
            window that fires the rule. Must be greater than 0.
          type: number
        threshold_window_minutes:
          description: >-
            For change rules, how many minutes earlier the baseline window ends,
            from 1 to 10080. A change rule fires only after it has collected
            data for window_minutes plus this value.
          type: integer
          maximum: 10080
        type:
          description: >-
            Type of rule: threshold fires when the metric crosses threshold;
            change fires when the metric moves by threshold_multiplier compared
            with an earlier window.
          type: string
          enum:
            - threshold
            - change
        updated_at:
          description: When the rule was last changed.
          type: string
        window_minutes:
          description: >-
            Length of the evaluation window in minutes: 1 to 60 for threshold
            rules. For change rules, 1 to 1440, or 10080 when
            threshold_window_minutes is also 10080.
          type: integer
          maximum: 10080
          minimum: 1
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
