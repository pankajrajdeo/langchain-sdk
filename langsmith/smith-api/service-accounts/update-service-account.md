---
title: "Update service account"
description: "Rename a service account or change its roles and workspaces."
source: "https://docs.langchain.com/langsmith/smith-api/service-accounts/update-service-account"
category: "docs"
tags: [docs, langsmith, smith-api, service-accounts, update-service-account]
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

# Update service account

> Rename a service account or change its roles and workspaces.

Changes apply to every credential of the account. Requires permission to
manage the account's keys, and, for access changes, permission to create a
service key with the resulting access. A credential cannot change its own
account.

## OpenAPI

**/langsmith/langsmith-platform-openapi.json patch /api/v1/service-accounts/{service_account_id}**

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
  /api/v1/service-accounts/{service_account_id}:
    patch:
      tags:
        - service-accounts
      summary: Update service account
      description: >-
        Rename a service account or change its roles and workspaces.

        Changes apply to every credential of the account. Requires permission to

        manage the account's keys, and, for access changes, permission to create
        a

        service key with the resulting access. A credential cannot change its
        own

        account.
      operationId: >-
        update_service_account_api_v1_service_accounts__service_account_id__patch
      parameters:
        - name: service_account_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
            title: Service Account Id
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ServiceAccountUpdateRequest'
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ServiceAccountDetail'
        '400':
          description: >-
            Invalid change, such as an empty workspace list or editing a tracing
            account or an agent's account.
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/ProblemDetails'
        '403':
          description: Insufficient permission for the account or the requested access.
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/ProblemDetails'
        '404':
          description: Service account not found.
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/ProblemDetails'
        '409':
          description: The account cannot take this change in its current state.
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/ProblemDetails'
        '422':
          description: Validation Error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/HTTPValidationError'
      security:
        - API Key: []
        - Organization ID: []
        - Bearer Auth: []
components:
  schemas:
    ServiceAccountUpdateRequest:
      properties:
        name:
          anyOf:
            - type: string
              maxLength: 255
              minLength: 1
            - type: 'null'
          title: Name
        role_id:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
          title: Role Id
        org_role_id:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
          title: Org Role Id
        workspaces:
          anyOf:
            - items:
                type: string
                format: uuid
              type: array
            - type: 'null'
          title: Workspaces
      additionalProperties: false
      type: object
      title: ServiceAccountUpdateRequest
      description: |-
        Change a service account. Omitted fields are left unchanged.

        Role and workspace changes apply to every credential of the account and
        require permission to create a service key with the resulting access.
        workspaces replaces the account's workspaces; it cannot make a workspace
        account org-wide or an org-wide account workspace-scoped.
    ServiceAccountDetail:
      properties:
        id:
          type: string
          format: uuid
          title: Id
        created_at:
          type: string
          format: date-time
          title: Created At
        updated_at:
          type: string
          format: date-time
          title: Updated At
        name:
          type: string
          title: Name
        organization_id:
          type: string
          format: uuid
          title: Organization Id
        default_workspace_id:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
          title: Default Workspace Id
        lifecycle:
          $ref: '#/components/schemas/ServiceAccountLifecycle'
          default: KEY_MANAGED
        kind:
          type: string
          enum:
            - SERVICE
            - TRACING
          title: Kind
        access_scope:
          $ref: '#/components/schemas/AccessScope'
        organization_identity_id:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
          title: Organization Identity Id
        role_id:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
          title: Role Id
        org_role_id:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
          title: Org Role Id
        workspace_ids:
          items:
            type: string
            format: uuid
          type: array
          title: Workspace Ids
          default: []
        api_keys:
          items:
            $ref: '#/components/schemas/APIKeyGetResponse'
          type: array
          title: Api Keys
          default: []
        last_used_at:
          anyOf:
            - type: string
              format: date-time
            - type: 'null'
          title: Last Used At
      type: object
      required:
        - id
        - created_at
        - updated_at
        - name
        - organization_id
        - default_workspace_id
        - kind
        - access_scope
      title: ServiceAccountDetail
      description: |-
        A service account, its access and its credentials.

        workspace_ids lists only workspaces you can read.
    ProblemDetails:
      properties:
        type:
          type: string
          title: Type
        title:
          type: string
          title: Title
        status:
          type: integer
          title: Status
        detail:
          type: string
          title: Detail
      type: object
      required:
        - type
        - title
        - status
        - detail
      title: ProblemDetails
      description: Problem details describing an error response, as defined by RFC 7807.
    HTTPValidationError:
      properties:
        detail:
          items:
            type: string
          type: array
          title: Detail
      type: object
      title: HTTPValidationError
    ServiceAccountLifecycle:
      type: string
      enum:
        - KEY_MANAGED
        - INDEPENDENT
        - AGENT_MANAGED
      title: ServiceAccountLifecycle
      description: |-
        What ends the account's life.

        key_managed: the account is deleted with its key.
        independent: the account is kept until it is deleted itself.
        agent_managed: the account belongs to one agent environment, holds no
        keys, and is changed and deleted only through that agent.
    AccessScope:
      type: string
      enum:
        - organization
        - workspace
      title: AccessScope
    APIKeyGetResponse:
      properties:
        created_at:
          anyOf:
            - type: string
              format: date-time
            - type: 'null'
          title: Created At
        id:
          type: string
          format: uuid
          title: Id
        short_key:
          type: string
          title: Short Key
        description:
          type: string
          title: Description
        read_only:
          type: boolean
          title: Read Only
          default: false
          deprecated: true
        last_used_at:
          anyOf:
            - type: string
              format: date-time
            - type: 'null'
          title: Last Used At
        expires_at:
          anyOf:
            - type: string
              format: date-time
            - type: 'null'
          title: Expires At
        revoked_at:
          anyOf:
            - type: string
              format: date-time
            - type: 'null'
          title: Revoked At
        workspace_names:
          anyOf:
            - items:
                type: string
              type: array
            - type: 'null'
          title: Workspace Names
        default_workspace_name:
          anyOf:
            - type: string
            - type: 'null'
          title: Default Workspace Name
        role_id:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
          title: Role Id
        org_role_id:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
          title: Org Role Id
        access_scope:
          anyOf:
            - $ref: '#/components/schemas/AccessScope'
            - type: 'null'
        created_by:
          anyOf:
            - type: string
            - type: 'null'
          title: Created By
        is_tracing_key:
          type: boolean
          title: Is Tracing Key
          default: false
        workspace_ids:
          items:
            type: string
            format: uuid
          type: array
          title: Workspace Ids
          default: []
        can_delete:
          type: boolean
          title: Can Delete
          description: >-
            Whether tracing-key deletion authority has been confirmed. Legacy
            key responses do not evaluate this capability.
          default: false
      type: object
      required:
        - id
        - short_key
        - description
      title: APIKeyGetResponse
      description: |-
        API key GET schema.

        role_id, org_role_id, and access_scope let clients render the key's
        current role state without a second round trip. For workspace-scoped
        service keys, org_role_id comes from the parent organization identity.
  securitySchemes:
    API Key:
      type: apiKey
      in: header
      name: X-API-Key
    Organization ID:
      type: apiKey
      in: header
      name: X-Organization-Id
    Bearer Auth:
      type: http
      description: >-
        Bearer tokens are used to authenticate from the UI. Must also specify
        x-tenant-id or x-organization-id (for org scoped apis).
      scheme: bearer

````
