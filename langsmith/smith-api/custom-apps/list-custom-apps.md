---
title: "List custom apps"
description: "Lists the workspace's own custom apps and the apps shared with its whole organization, newest first. Items never include files; get an app with include_files=true to read them."
source: "https://docs.langchain.com/langsmith/smith-api/custom-apps/list-custom-apps"
category: "docs"
tags: [docs, langsmith, smith-api, custom-apps, list-custom-apps]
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

# List custom apps

> Lists the workspace's own custom apps and the apps shared with its whole organization, newest first. Items never include files; get an app with include_files=true to read them.

## OpenAPI

**/langsmith/langsmith-platform-openapi.json get /api/v2/custom-apps**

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
  /api/v2/custom-apps:
    get:
      tags:
        - custom-apps
      summary: List custom apps
      description: >-
        Lists the workspace's own custom apps and the apps shared with its whole
        organization, newest first. Items never include files; get an app with
        include_files=true to read them.
      parameters:
        - description: Number of apps per page
          name: page_size
          in: query
          schema:
            type: integer
            maximum: 100
            minimum: 1
            title: Page Size
            default: 20
        - description: The next_cursor of the previous page
          name: cursor
          in: query
          schema:
            type: string
            title: Cursor
        - description: Only apps shown in this context
          name: context_type
          in: query
          schema:
            type: string
            enum:
              - none
              - annotation_queue
              - thread
            title: Context Type
        - description: >-
            Only apps tagged with every one of these tag value IDs in this
            workspace
          name: tag_value_id
          in: query
          style: form
          explode: true
          schema:
            items:
              type: string
            type: array
            title: Tag Value Id
        - description: Include apps that have never been deployed
          name: include_undeployed
          in: query
          schema:
            type: boolean
            default: false
            title: Include Undeployed
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/customapps.ListCustomAppsResponse'
        '400':
          description: Bad Request
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/customapps.CustomAppProblem'
        '403':
          description: Forbidden
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/customapps.CustomAppProblem'
      security:
        - API Key: []
          Tenant ID: []
        - Bearer Auth: []
          Tenant ID: []
components:
  schemas:
    customapps.ListCustomAppsResponse:
      type: object
      required:
        - items
        - next_cursor
      properties:
        items:
          type: array
          items:
            $ref: '#/components/schemas/customapps.CustomApp'
        next_cursor:
          description: Pass as cursor to get the next page; null on the last page.
          anyOf:
            - type: string
            - type: 'null'
    customapps.CustomAppProblem:
      type: object
      required:
        - detail
        - status
        - title
        - type
      properties:
        code:
          description: |-
            Identifies an error a client can act on, such as
            custom_app_limit_reached.
          type: string
        detail:
          type: string
        instance:
          type: string
        remedy:
          type: string
        status:
          type: integer
        title:
          type: string
        type:
          type: string
    customapps.CustomApp:
      type: object
      required:
        - context_type
        - created_at
        - current_version
        - entrypoint
        - id
        - is_deployed
        - name
        - scope
        - tenant_id
        - updated_at
        - views_7d
      properties:
        context_type:
          description: >-
            Where the app is shown: none for a standalone app, annotation_queue
            or

            thread for an app shown alongside an annotation queue or a thread.
          allOf:
            - $ref: '#/components/schemas/customapps.ContextType'
        created_at:
          type: string
          format: date-time
        created_by:
          description: The name of the user who created the app.
          type: string
        current_version:
          description: The bundle's version, incremented each time new files are published.
          type: integer
        entrypoint:
          description: The path of the bundle file that renders the app.
          type: string
        files:
          description: >-
            The app's bundle: file contents keyed by relative path. Only create,
            get

            and update return it, and the v2 get returns it only when
            include_files is

            true.
          type: object
          additionalProperties:
            type: string
        id:
          type: string
          format: uuid
        is_deployed:
          description: |-
            Whether the app has been deployed. Lists hide undeployed apps unless
            include_undeployed is set.
          type: boolean
        name:
          type: string
        scope:
          description: |-
            Who can see the app: workspace for the workspace that owns it,
            organization for every workspace in the organization.
          allOf:
            - $ref: '#/components/schemas/customapps.Scope'
        tenant_id:
          description: >-
            The workspace that owns the app; null for an app shared with the
            whole

            organization.
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
        updated_at:
          type: string
          format: date-time
        updated_by:
          description: The name of the user who last updated the app.
          type: string
        views_7d:
          description: >-
            Views of the app over the last 7 days. Only list responses count
            views;

            other responses return 0.
          type: integer
    customapps.ContextType:
      type: string
      enum:
        - none
        - annotation_queue
        - thread
      x-enum-varnames:
        - ContextTypeNone
        - ContextTypeAnnotationQueue
        - ContextTypeThread
    customapps.Scope:
      type: string
      enum:
        - workspace
        - organization
      x-enum-varnames:
        - ScopeWorkspace
        - ScopeOrganization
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
