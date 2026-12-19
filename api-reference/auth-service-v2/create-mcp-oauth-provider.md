---
title: "Create Mcp Oauth Provider"
description: "Create an OAuth provider via MCP auto-discovery."
source: "https://docs.langchain.com/api-reference/auth-service-v2/create-mcp-oauth-provider"
category: "docs"
tags: [docs, api-reference, auth-service-v2, create-mcp-oauth-provider]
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

# Create Mcp Oauth Provider

> Create an OAuth provider via MCP auto-discovery.

## OpenAPI

**https://api.host.langchain.com/openapi.json post /v2/auth/providers/mcp-discover**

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
  /v2/auth/providers/mcp-discover:
    post:
      tags:
        - Auth Service (v2)
      summary: Create Mcp Oauth Provider
      description: Create an OAuth provider via MCP auto-discovery.
      operationId: create_mcp_oauth_provider_v2_auth_providers_mcp_discover_post
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/MCPOAuthProviderCreateRequest'
        required: true
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OAuthProviderResponse'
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
    MCPOAuthProviderCreateRequest:
      properties:
        provider_id:
          type: string
          title: Provider Id
        name:
          type: string
          title: Name
        mcp_server_url:
          type: string
          title: Mcp Server Url
        allowed_redirect_uris:
          items:
            type: string
          type: array
          title: Allowed Redirect Uris
      type: object
      required:
        - provider_id
        - name
        - mcp_server_url
      title: MCPOAuthProviderCreateRequest
      description: Request model for creating OAuth provider via MCP auto-discovery.
    OAuthProviderResponse:
      properties:
        id:
          type: string
          title: Id
        organization_id:
          type: string
          title: Organization Id
        provider_id:
          type: string
          title: Provider Id
        name:
          type: string
          title: Name
        client_id:
          type: string
          title: Client Id
        auth_url:
          anyOf:
            - type: string
            - type: 'null'
          title: Auth Url
        token_url:
          type: string
          title: Token Url
        grant_type:
          $ref: '#/components/schemas/OAuthGrantType'
          default: authorization_code
        scopes:
          items:
            type: string
          type: array
          title: Scopes
        token_params:
          $ref: '#/components/schemas/ClientCredentialsTokenParams-Output'
        uses_pkce:
          type: boolean
          title: Uses Pkce
        code_challenge_method:
          anyOf:
            - type: string
            - type: 'null'
          title: Code Challenge Method
        provider_type:
          anyOf:
            - type: string
            - type: 'null'
          title: Provider Type
        mcp_server_url:
          anyOf:
            - type: string
            - type: 'null'
          title: Mcp Server Url
        token_endpoint_auth_method:
          type: string
          title: Token Endpoint Auth Method
          default: client_secret_post
        authorization_params:
          additionalProperties:
            type: string
          type: object
          title: Authorization Params
        is_dynamic_client:
          type: boolean
          title: Is Dynamic Client
          default: false
        allowed_redirect_uris:
          items:
            type: string
          type: array
          title: Allowed Redirect Uris
        default_redirect_uri:
          anyOf:
            - type: string
            - type: 'null'
          title: Default Redirect Uri
        created_at:
          type: string
          format: date-time
          title: Created At
        updated_at:
          type: string
          format: date-time
          title: Updated At
      type: object
      required:
        - id
        - organization_id
        - provider_id
        - name
        - client_id
        - token_url
        - uses_pkce
        - code_challenge_method
        - created_at
        - updated_at
      title: OAuthProviderResponse
      description: Response model for OAuth provider.
    HTTPValidationError:
      properties:
        detail:
          items:
            $ref: '#/components/schemas/ValidationError'
          type: array
          title: Detail
      type: object
      title: HTTPValidationError
    OAuthGrantType:
      type: string
      enum:
        - authorization_code
        - client_credentials
      title: OAuthGrantType
      description: OAuth 2 grant a provider uses to obtain access tokens.
    ClientCredentialsTokenParams-Output:
      properties:
        audience:
          anyOf:
            - type: string
              maxLength: 1000
              minLength: 1
            - type: 'null'
          title: Audience
        resource:
          items:
            type: string
          type: array
          maxItems: 10
          title: Resource
      additionalProperties: false
      type: object
      title: ClientCredentialsTokenParams
      description: Optional extra fields for a client_credentials token request.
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
