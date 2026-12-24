---
title: "Put file"
description: "Creates or replaces one file of an agent or skill repository with the request body's bytes, as a new commit. Any content is accepted as is, text or binary, up to 25 MiB. Write to \"latest\", or to the..."
source: "https://docs.langchain.com/langsmith/smith-api/directories/put-file"
category: "docs"
tags: [docs, langsmith, smith-api, directories, put-file]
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

# Put file

> Creates or replaces one file of an agent or skill repository with the request body's bytes, as a new commit. Any content is accepted as is, text or binary, up to 25 MiB. Write to "latest", or to the commit the change is based on, which fails with 409 if the repository has moved past it.

## OpenAPI

**/langsmith/langsmith-platform-openapi.json put /api/v1/platform/hub/repos/{owner}/{repo}/files/{commit}/{file_path}**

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
  /api/v1/platform/hub/repos/{owner}/{repo}/files/{commit}/{file_path}:
    put:
      tags:
        - directories
      summary: Put file
      description: >-
        Creates or replaces one file of an agent or skill repository with the
        request body's bytes, as a new commit. Any content is accepted as is,
        text or binary, up to 25 MiB. Write to "latest", or to the commit the
        change is based on, which fails with 409 if the repository has moved
        past it.
      parameters:
        - description: Repository owner handle or '-' for current tenant
          name: owner
          in: path
          required: true
          schema:
            type: string
        - description: Repository handle
          name: repo
          in: path
          required: true
          schema:
            type: string
        - description: '''latest'', or the hash of the commit the change is based on'
          name: commit
          in: path
          required: true
          schema:
            type: string
        - description: File path within the repository
          name: file_path
          in: path
          required: true
          schema:
            type: string
      requestBody:
        required: true
        content:
          application/octet-stream:
            schema:
              type: string
              format: binary
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/directory.CommitResponse'
        '201':
          description: Commit created
          headers:
            Location:
              description: URL of the file at the created commit
              schema:
                type: string
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/directory.CommitResponse'
        '400':
          description: Bad Request
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/directory.errorResponse'
        '403':
          description: Forbidden
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/directory.errorResponse'
        '404':
          description: Not Found
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/directory.errorResponse'
        '409':
          description: Conflict
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/directory.errorResponse'
        '413':
          description: the file is over 25 MiB
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/directory.errorResponse'
      security:
        - API Key: []
        - Tenant ID: []
        - Bearer Auth: []
components:
  schemas:
    directory.CommitResponse:
      type: object
      properties:
        commit:
          $ref: '#/components/schemas/directory.CommitInfo'
    directory.errorResponse:
      type: object
      required:
        - detail
        - status
        - title
        - type
      properties:
        code:
          type: string
        conflicting_path:
          type: string
        detail:
          type: string
        path:
          type: string
        rule:
          type: string
        status:
          type: integer
        title:
          type: string
        type:
          type: string
    directory.CommitInfo:
      type: object
      properties:
        commit_hash:
          type: string
        created_at:
          type: string
        id:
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
