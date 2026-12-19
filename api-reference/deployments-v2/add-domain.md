---
title: "Add Domain"
description: "https://api.host.langchain.com/openapi.json post /v2/deployments/{deployment_id}/custom-domain"
source: "https://docs.langchain.com/api-reference/deployments-v2/add-domain"
category: "docs"
tags: [docs, api-reference, deployments-v2, add-domain]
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

# Add Domain

## OpenAPI

**https://api.host.langchain.com/openapi.json post /v2/deployments/{deployment_id}/custom-domain**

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
  /v2/deployments/{deployment_id}/custom-domain:
    post:
      tags:
        - Deployments (v2)
      summary: Add Domain
      operationId: add_domain_v2_deployments__deployment_id__custom_domain_post
      parameters:
        - name: deployment_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
            title: Deployment Id
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/DomainRequest'
      responses:
        '201':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/DomainResponse'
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
    DomainRequest:
      properties:
        hostname:
          type: string
          maxLength: 254
          title: Hostname
      type: object
      required:
        - hostname
      title: DomainRequest
    DomainResponse:
      properties:
        hostname:
          type: string
          title: Hostname
        cname_target:
          type: string
          title: Cname Target
        txt_name:
          type: string
          title: Txt Name
        txt_value:
          type: string
          title: Txt Value
        state:
          type: string
          enum:
            - PENDING_DNS
            - ISSUING_CERTIFICATE
            - ACTIVE
            - FAILED
          title: State
        error:
          anyOf:
            - type: string
            - type: 'null'
          title: Error
      type: object
      required:
        - hostname
        - cname_target
        - txt_name
        - txt_value
        - state
        - error
      title: DomainResponse
    HTTPValidationError:
      properties:
        detail:
          items:
            $ref: '#/components/schemas/ValidationError'
          type: array
          title: Detail
      type: object
      title: HTTPValidationError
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
