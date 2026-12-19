---
title: "List Github Installation Refs"
description: "List a repository's branches or tags."
source: "https://docs.langchain.com/api-reference/integrations-v2/list-github-installation-refs"
category: "docs"
tags: [docs, api-reference, integrations-v2, list-github-installation-refs]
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

# List Github Installation Refs

> List a repository's branches or tags.

## OpenAPI

**https://api.host.langchain.com/openapi.json get /v2/integrations/github/installations/{integration_id}/refs**

````yaml
openapi: 3.1.0
info:
  title: LangSmith Deployment Control Plane API
  description: >
    The LangSmith Deployment Control Plane API is used to programmatically
    create and manage

    Agent Server deployments. For example, the APIs can be orchestrated to

    create custom CI/CD workflows.

    ## Host

    https://api.host.langchain.com

    ## Authentication

    To authenticate with the LangSmith Deployment Control Plane API, set the
    `X-Api-Key` header

    to a valid [LangSmith API
    key](https://docs.langchain.com/langsmith/create-account-api-key#create-a-pat-or-service-key).

    ## Versioning

    Each endpoint path is prefixed with a version (e.g. `v1`, `v2`).

    ## Quick Start

    1. Call `POST /v2/deployments` to create a new Deployment. The response body
    contains the Deployment ID (`id`) and the ID of the latest (and first)
    revision (`latest_revision_id`).

    1. Call `GET /v2/deployments/{deployment_id}` to retrieve the Deployment.
    Set `deployment_id` in the URL to the value of Deployment ID (`id`).

    1. Poll for revision `status` until `status` is `DEPLOYED` by calling `GET
    /v2/deployments/{deployment_id}/revisions/{latest_revision_id}`.

    1. Call `PATCH /v2/deployments/{deployment_id}` to update the deployment.
  version: 0.1.0
servers: []
security: []
paths:
  /v2/integrations/github/installations/{integration_id}/refs:
    get:
      tags:
        - Integrations (v2)
      summary: List Github Installation Refs
      description: List a repository's branches or tags.
      operationId: >-
        list_github_installation_refs_v2_integrations_github_installations__integration_id__refs_get
      parameters:
        - name: integration_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
            title: Integration ID
            description: GitHub integration ID.
          description: GitHub integration ID.
        - name: page_size
          in: query
          required: false
          schema:
            type: integer
            maximum: 100
            minimum: 1
            description: Maximum number of resources to return.
            default: 20
            title: Page Size
          description: Maximum number of resources to return.
        - name: cursor
          in: query
          required: false
          schema:
            anyOf:
              - type: string
              - type: 'null'
            description: Opaque cursor returned by the previous page.
            title: Cursor
          description: Opaque cursor returned by the previous page.
        - name: repo_url
          in: query
          required: true
          schema:
            type: string
            description: Full GitHub repository URL.
            title: Repo Url
          description: Full GitHub repository URL.
        - name: kind
          in: query
          required: true
          schema:
            enum:
              - branch
              - tag
            type: string
            description: Whether to list branches or tags.
            title: Kind
          description: Whether to list branches or tags.
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/GithubRefsList'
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
    GithubRefsList:
      properties:
        items:
          items:
            $ref: '#/components/schemas/GithubRef'
          type: array
          title: Items
        next_cursor:
          anyOf:
            - type: string
            - type: 'null'
          title: Next Cursor
      type: object
      required:
        - items
      title: GithubRefsList
      description: A page of a repository's branches or tags.
    HTTPValidationError:
      properties:
        detail:
          items:
            $ref: '#/components/schemas/ValidationError'
          type: array
          title: Detail
      type: object
      title: HTTPValidationError
    GithubRef:
      properties:
        name:
          type: string
          title: Name
        ref:
          type: string
          title: Ref
        kind:
          type: string
          enum:
            - branch
            - tag
          title: Kind
        is_default:
          type: boolean
          title: Is Default
          description: Whether this is the repository's default branch.
          default: false
      type: object
      required:
        - name
        - ref
        - kind
      title: GithubRef
    ValidationError:
      properties:
        loc:
          items:
            anyOf:
              - type: string
              - type: integer
          type: array
          title: Location
        msg:
          type: string
          title: Message
        type:
          type: string
          title: Error Type
        input:
          title: Input
        ctx:
          type: object
          title: Context
      type: object
      required:
        - loc
        - msg
        - type
      title: ValidationError

````
