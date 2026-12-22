---
title: "Update an MCP server"
description: "Turns a personal MCP server or built-in on or off for the whole workspace, replaces an OpenAPI server's document and operations, or replaces the OAuth scopes of a server on a shared OAuth connection..."
source: "https://docs.langchain.com/langsmith/tool-gateway-api/adding-tools/update-an-mcp-server"
category: "docs"
tags: [docs, langsmith, tool-gateway-api, adding-tools, update-an-mcp-server]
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

# Update an MCP server

> Turns a personal MCP server or built-in on or off for the whole workspace, replaces an OpenAPI server's document and operations, or replaces the OAuth scopes of a server on a shared OAuth connection. Turning a server on or off requires workspaces:integrations:manage or workspaces:manage. An OpenAPI update requires mcp-servers:update on a workspace server, plus workspaces:credentials:manage when it moves the base URL of a server with a stored credential, or mcp-servers:create-personal or mcp-servers:create on your own personal server. Send enabled alone, or the OpenAPI fields alone. Changing OAuth scopes requires the same permissions as turning a server on or off, and only a personal server's owner can change its scopes. Calls to a server that is off are rejected. A built-in's switch is the same one Fleet uses. Workspace MCP servers can't be turned off yet. An OpenAPI update keeps each tool's name for the same operationId. It is refused with 409 openapi_operation_changed when an operation moves to a new method, path, or base URL, unless confirm_changes is true, and with 409 openapi_tool_in_use when it removes a tool a tool kit uses; the kits field names the kits you can see. Without openapi or openapi_url, the document is fetched again from its stored URL.

## OpenAPI

**/langsmith/tool-gateway-openapi.json patch /v1/managed-tools/servers/{id}**

````yaml
openapi: 3.1.0
info:
  description: >-
    LangSmith Tool Gateway lets your applications, agents, and MCP clients call
    MCP tools with each caller's own credentials.

    ## Start here

    1. Register an MCP server or select a built-in integration.

    2. Connect each user's OAuth account or API key when the integration
    requires one.

    3. Optionally create a tool kit containing selected tools.

    4. Call the server or tool kit MCP endpoint from your application, agent, or
    development environment.

    ## API surfaces

    **Management APIs** configure Tool Gateway: `/servers` registers and lists
    MCP servers, `/servers/{id}/credential` manages the current user's
    credential, `/kits` manages curated tool kits, and `/oidc-connection` links
    your identity provider.

    **MCP APIs** discover and invoke tools through standard MCP methods such as
    `tools/list` and `tools/call`: `/servers/{id}/mcp` exposes one server and
    `/kits/{kit_id}/mcp` exposes a tool kit.

    ## Choose who you're calling as

    | You call as | Send |

    | --- | --- |

    | Yourself | A personal `X-Api-Key`, or `Authorization: Bearer
    {langsmith_token}`, plus `X-Tenant-Id` |

    | A user, from your trusted backend | A workspace `X-Api-Key`, the user's
    `Authorization: Bearer {oidc_token}` (or `X-LangSmith-Identity`), and
    `X-Tenant-Id`. Listing servers and MCP calls only |

    | An agent | An API key bound to the agent's environment as `X-Api-Key`,
    plus `X-Tenant-Id` |

    | A profile | `X-Api-Key`, `X-LangSmith-Profile`, and `X-Tenant-Id`.
    Requires workspaces:credentials:use or agent-auth-credentials:use |

    | A user, with your identity provider | The user's `Authorization: Bearer
    {oidc_token}` alone. MCP calls only; built-ins also need `X-Tenant-Id` |

    `X-Tenant-Id` selects a workspace; it does not authenticate you. Service
    keys are not supported, except LangSmith's internal Agent Builder service
    key, which may list servers and make MCP calls, and may change servers and
    credentials only as the user it acts for.

    ## When you're not connected yet

    An MCP call that needs your credential returns 428 with a
    `verification_url`. Open it, connect, and retry. If your client declares
    `elicitation.url`, you get an MCP URL elicitation instead: a -32042 error on
    a 2025-11-25 `initialize`, or an `input_required` result on a 2026-07-28
    `tools/call`. Each names its connection in
    `_meta["com.langchain.langsmith/credential"]`, with `auth_id`, the session
    to check for completion. An agent or profile gets 409 instead; an admin
    connects it.

    ## When a call needs approval

    An approval policy can require your OK before a tool runs. Tool Gateway asks
    through an MCP form elicitation on protocol 2026-07-28 or later and runs the
    call when you accept it on retry. A client that can't show the form gets
    403.

    ## When a server asks you for input

    On protocol 2026-07-28 or later, a tool kit passes the `elicitation`
    capability your `tools/call` declares to the server behind the tool when
    that server also uses 2026-07-28, and relays that server's `input_required`
    result. An elicitation in a mode your request didn't declare returns a
    -32021 MissingRequiredClientCapabilities error naming the mode, and any
    other input request fails the call. Input request keys starting with
    `langsmith_` are reserved for Tool Gateway's own prompts, so a server that
    uses one fails the call. Answer its `inputRequests` and retry with your
    `inputResponses` and the exact `requestState` you received. The
    `requestState` works only for the same caller, tool and arguments, and
    expires after 10 minutes. A server whose request state would seal to more
    than 512 KiB, half a request, fails the call. A call you already approved
    isn't asked again.

    ## Search mode

    `/kits/{kit_id}/mcp?mode=search` lists three tools, `search_tools`,
    `get_tool`, and `call_tool`, instead of every tool. Use it when your host
    puts every listed tool in the model prompt, for example with the me kit
    (`kit_id` = `me`). Calling a tool by name works in both modes.

    Tool Gateway must be enabled for the organization. Endpoint descriptions
    list the required workspace permissions.
  title: LangSmith Tool Gateway API
  contact: {}
  version: v1
servers:
  - url: https://api.smith.langchain.com
    description: GCP US
  - url: https://eu.api.smith.langchain.com
    description: GCP EU
  - url: https://apac.api.smith.langchain.com
    description: GCP APAC
  - url: https://aws.api.smith.langchain.com
    description: AWS US
security: []
tags:
  - description: Register your own MCP servers (public, OAuth or API key) or use built-ins.
    name: Adding tools
  - description: >-
      Store credentials for yourself, an agent, a profile or the whole
      workspace.
    name: Connecting tools
  - description: Serve tools through tool kits, the me kit or a single server.
    name: Exposing tools
  - description: >-
      List and call tools, choose who you act as, and handle connect and
      approval prompts.
    name: Calling tools
paths:
  /v1/managed-tools/servers/{id}:
    patch:
      tags:
        - Adding tools
      summary: Update an MCP server
      description: >-
        Turns a personal MCP server or built-in on or off for the whole
        workspace, replaces an OpenAPI server's document and operations, or
        replaces the OAuth scopes of a server on a shared OAuth connection.
        Turning a server on or off requires workspaces:integrations:manage or
        workspaces:manage. An OpenAPI update requires mcp-servers:update on a
        workspace server, plus workspaces:credentials:manage when it moves the
        base URL of a server with a stored credential, or
        mcp-servers:create-personal or mcp-servers:create on your own personal
        server. Send enabled alone, or the OpenAPI fields alone. Changing OAuth
        scopes requires the same permissions as turning a server on or off, and
        only a personal server's owner can change its scopes. Calls to a server
        that is off are rejected. A built-in's switch is the same one Fleet
        uses. Workspace MCP servers can't be turned off yet. An OpenAPI update
        keeps each tool's name for the same operationId. It is refused with 409
        openapi_operation_changed when an operation moves to a new method, path,
        or base URL, unless confirm_changes is true, and with 409
        openapi_tool_in_use when it removes a tool a tool kit uses; the kits
        field names the kits you can see. Without openapi or openapi_url, the
        document is fetched again from its stored URL.
      operationId: updateManagedToolsServer
      parameters:
        - description: Server ID, or a built-in server's key
          name: id
          in: path
          required: true
          schema:
            type: string
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UpdateServerRequest'
        description: Server changes
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Server'
            application/problem+json:
              schema:
                $ref: '#/components/schemas/Server'
        '400':
          description: >-
            Invalid request, a workspace MCP server, which can't be turned off
            yet, an invalid OpenAPI document or operation, or scopes the
            server's OAuth connection doesn't allow.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ToolGatewayProblem'
            application/problem+json:
              schema:
                $ref: '#/components/schemas/ToolGatewayProblem'
        '401':
          description: Missing or invalid authentication.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ToolGatewayProblem'
            application/problem+json:
              schema:
                $ref: '#/components/schemas/ToolGatewayProblem'
        '403':
          description: >-
            Tool Gateway isn't enabled for your organization, or you lack the
            required permission.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ToolGatewayProblem'
            application/problem+json:
              schema:
                $ref: '#/components/schemas/ToolGatewayProblem'
        '404':
          description: MCP server not found.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ToolGatewayProblem'
            application/problem+json:
              schema:
                $ref: '#/components/schemas/ToolGatewayProblem'
        '408':
          description: The request body did not arrive within the server time limit.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ToolGatewayProblem'
            application/problem+json:
              schema:
                $ref: '#/components/schemas/ToolGatewayProblem'
        '409':
          description: The OpenAPI update moves or removes tools that tool kits rely on.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ToolGatewayProblem'
            application/problem+json:
              schema:
                $ref: '#/components/schemas/ToolGatewayProblem'
        '413':
          description: Request body is too large.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ToolGatewayProblem'
            application/problem+json:
              schema:
                $ref: '#/components/schemas/ToolGatewayProblem'
        '500':
          description: Internal server error.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ToolGatewayProblem'
            application/problem+json:
              schema:
                $ref: '#/components/schemas/ToolGatewayProblem'
        '501':
          description: OpenAPI servers aren't available in this deployment.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ToolGatewayProblem'
            application/problem+json:
              schema:
                $ref: '#/components/schemas/ToolGatewayProblem'
        '502':
          description: The OpenAPI document URL didn't return a document.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ToolGatewayProblem'
            application/problem+json:
              schema:
                $ref: '#/components/schemas/ToolGatewayProblem'
        '503':
          description: >-
            The OpenAPI document URL couldn't be reached, or too many documents
            are being read.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ToolGatewayProblem'
            application/problem+json:
              schema:
                $ref: '#/components/schemas/ToolGatewayProblem'
        '504':
          description: Fetching the OpenAPI document timed out.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ToolGatewayProblem'
            application/problem+json:
              schema:
                $ref: '#/components/schemas/ToolGatewayProblem'
      security:
        - API Key: []
          Tenant ID: []
        - Bearer Auth: []
          Tenant ID: []
components:
  schemas:
    UpdateServerRequest:
      description: Changes to a registered MCP server.
      type: object
      properties:
        confirm_changes:
          description: >-
            Allows an operation to keep its operationId but move to a new method
            or path. The change is audited.
          type: boolean
        connection:
          description: >-
            New OAuth scopes for a server on a shared OAuth connection. Send it
            without the OpenAPI fields.
          allOf:
            - $ref: '#/components/schemas/UpdateServerConnection'
        enabled:
          description: >-
            Whether workspace members can use the server. Send it alone, without
            the OpenAPI fields.
          type: boolean
        openapi:
          description: >-
            New OpenAPI 3.0 or 3.1 document, or Google API Discovery document,
            of an OpenAPI server, as JSON or YAML text or a JSON object, up to
            10 MB, or a JSON document up to 25 MB, the request size limit, cut
            down to operations. Set this or openapi_url.
          type: string
        openapi_url:
          description: >-
            HTTPS URL to fetch the new OpenAPI document from, up to 10 MB, or 48
            MB for a JSON document. Set this or openapi.
          type: string
          example: https://api.example.com/openapi.json
        operations:
          description: >-
            operationIds to serve as tools, up to 100. Omit to keep the current
            selection.
          type: array
          items:
            type: string
    Server:
      description: An MCP server or built-in integration available to the workspace.
      type: object
      properties:
        connected:
          description: >-
            Whether the current user's upstream credential is currently usable.
            Public

            servers are always connected.
          type: boolean
        connection:
          description: Authentication the upstream server requires from each user.
          allOf:
            - $ref: '#/components/schemas/ServerConnection'
        credential_source:
          description: >-
            Whose credential calls to the server use: workspace when a workspace

            admin stored one for every caller, caller when the current user's
            own

            credential is used, and none otherwise. Omitted where credential
            state is

            not reported.
          enum:
            - workspace
            - caller
            - none
          allOf:
            - $ref: '#/components/schemas/CredentialSource'
        credential_status:
          description: |-
            The current user's credential state. connected matches Connected;
            unavailable means the state could not be checked, not that the user
            must connect.
          allOf:
            - $ref: '#/components/schemas/CredentialStatus'
        description:
          description: >-
            One-line summary of what a vendor built-in does. Omitted for other
            servers.
          type: string
        enabled:
          description: >-
            Whether workspace members can use the server. A workspace admin can
            turn

            a server off for the whole workspace.
          type: boolean
        has_credential:
          description: |-
            Whether the current user has stored a credential. The credential may
            still require renewal or correction.
          type: boolean
        icon_dark_url:
          description: >-
            HTTPS URL of a drawing of the icon for dark backgrounds, set only
            when

            there is one: a built-in logo that does not read on a dark
            background,

            or an icon a registered server marks as designed for a dark theme.
          type: string
        icon_source:
          description: >-
            Where a registered server's icon_url comes from: custom when a
            workspace

            member uploaded a logo, which wins, or server when the server
            advertises

            it. Omitted for built-ins and when there is no icon.
          enum:
            - custom
            - server
          allOf:
            - $ref: '#/components/schemas/managedtools.IconSource'
        icon_url:
          description: >-
            HTTPS URL of the server's icon, for an image element. For a built-in
            it

            is the LangSmith logo; for a registered server it is the icon the
            server

            advertises, on the server's own domain. Omitted when there is none,
            or

            the server has not been reached yet.
          type: string
        id:
          description: Registered server UUID, or the integration key for a built-in.
          type: string
        key:
          description: Stable built-in integration key. Empty for registered servers.
          type: string
        kind:
          description: >-
            What a registered server calls: an MCP server, or a REST API from an
            OpenAPI document. Empty for built-ins.
          enum:
            - mcp
            - openapi
          allOf:
            - $ref: '#/components/schemas/ServerKind'
        name:
          description: MCP server or built-in name.
          type: string
          example: Linear
        openapi:
          description: >-
            The OpenAPI document an OpenAPI server serves. Set only when kind is
            openapi.
          allOf:
            - $ref: '#/components/schemas/ServerOpenAPI'
        owned_by:
          description: >-
            The member who owns a personal server. Set only when a workspace
            admin

            lists every member's personal servers with owned_by=any.
          allOf:
            - $ref: '#/components/schemas/ServerOwner'
        owner:
          description: >-
            Whether the server is a LangSmith built-in or registered by the
            workspace.
          allOf:
            - $ref: '#/components/schemas/ServerOwnerType'
        scope:
          description: >-
            Who can see a registered server: the whole workspace, or only the
            user

            who registered it. Empty for built-ins.
          enum:
            - personal
            - workspace
          allOf:
            - $ref: '#/components/schemas/ServerScope'
        tools:
          description: Known tools for built-in integrations.
          type: array
          items:
            $ref: '#/components/schemas/BuiltinTool'
        upstream_url:
          description: Registered upstream MCP server URL.
          type: string
        url:
          description: Tool Gateway MCP endpoint that clients connect to.
          type: string
        warnings:
          description: >-
            Notes about the server's setup, such as a large tool count. Only in
            create and update responses.
          type: array
          items:
            type: string
        website_url:
          description: >-
            The vendor's website, for a vendor built-in. Omitted for other
            servers.
          type: string
    ToolGatewayProblem:
      description: An RFC 7807 problem details error, with LangSmith extensions.
      type: object
      required:
        - status
        - title
        - type
      properties:
        code:
          description: |-
            LangSmith extension: stable machine-readable error code, such as
            missing_permission or monthly_tool_call_limit.
          type: string
        detail:
          description: Explanation of this occurrence of the problem.
          type: string
        instance:
          description: URI reference of the request that caused the problem.
          type: string
        kits:
          description: 'LangSmith extension: tool kits you can see that block the change.'
          type: array
          items:
            $ref: '#/components/schemas/ToolGatewayProblemKit'
        permission:
          description: 'LangSmith extension: the permission the operation requires.'
          type: string
        remedy:
          description: 'LangSmith extension: what you can do to fix the error.'
          type: string
        servers:
          description: >-
            LangSmith extension: linked servers whose tool name prefixes
            overlap.
          type: array
          items:
            $ref: '#/components/schemas/ToolGatewayProblemServer'
        status:
          description: HTTP status code of the response.
          type: integer
        title:
          description: Short summary of the problem type.
          type: string
        type:
          description: URI reference that identifies the problem type.
          type: string
    UpdateServerConnection:
      description: New OAuth scopes for a server on a shared OAuth connection.
      type: object
      required:
        - scopes
      properties:
        scopes:
          description: >-
            OAuth scopes replacing the current ones, from the connection's
            allowed_scopes. An empty list removes them.
          type: array
          items:
            type: string
    ServerConnection:
      description: >-
        How the upstream MCP server authenticates you. Credential values are
        never returned.
      type: object
      properties:
        agent_auth_connection_slug:
          description: Manually configured OAuth connection slug.
          type: string
        agent_only:
          description: >-
            Only an agent can hold the credential, such as an agent's own bot
            token. A user or a profile cannot connect it.
          type: boolean
        fields:
          description: Headers a user must supply for a secret connection.
          type: array
          items:
            $ref: '#/components/schemas/SecretField'
        grant_type:
          description: |-
            OAuth grant type of the manually configured connection. A
            client_credentials token belongs to the app, so a workspace admin
            connects it for the workspace or an agent instead of each user.
          type: string
          enum:
            - authorization_code
            - client_credentials
        headers:
          description: >-
            Headers sent with the OAuth token on every call to an oauth MCP
            server, such as the environment a multi-tenant server should use.
            Values are stored with the server, not as credentials, and are never
            returned.
          type: array
          items:
            $ref: '#/components/schemas/ServerHeader'
        oauth_setup:
          description: >-
            Settings you use to register your workspace's own OAuth app; set
            only for built-ins that need one.
          allOf:
            - $ref: '#/components/schemas/OAuthSetup'
        scopes:
          description: >-
            OAuth scopes the server needs. A custom server can set them only
            with agent_auth_connection_slug.
          type: array
          items:
            type: string
        slug:
          description: >-
            Agent Auth connection the server's credentials live under: the
            manual

            slug, a managed app's or built-in's, or the server's own mt-<id>.
            Empty

            for a server that needs no credential. Read-only; ignored on create
            and

            update.
          type: string
          readOnly: true
          example: langsmith-google
        type:
          description: 'Upstream authentication method: none, oauth, or secret.'
          allOf:
            - $ref: '#/components/schemas/ConnectionType'
          example: oauth
    CredentialSource:
      description: >-
        Whose credential calls to a server use. workspace: the credential a
        workspace admin stored for every caller. caller: the current user's own
        credential. none: no stored credential.
      type: string
      enum:
        - workspace
        - caller
        - none
    CredentialStatus:
      description: >-
        The current user's credential state for a server. Clients must tolerate
        values added later. connected: the credential is usable; public servers
        are always connected. needs_connect: the user has no credential.
        needs_reconnect: the stored credential must be authorized again.
        unavailable: the state could not be checked; it says nothing about the
        credential itself.
      type: string
      enum:
        - connected
        - needs_connect
        - needs_reconnect
        - unavailable
    managedtools.IconSource:
      type: string
      enum:
        - custom
        - server
    ServerKind:
      description: >-
        What a registered server calls. mcp: an upstream MCP server. openapi: a
        REST API described by an OpenAPI document.
      type: string
      enum:
        - mcp
        - openapi
    ServerOpenAPI:
      description: The OpenAPI document an OpenAPI server serves.
      type: object
      properties:
        operations:
          description: operationIds served as tools.
          type: array
          items:
            type: string
        source_url:
          description: >-
            URL the document was fetched from. Omitted when the document was
            pasted.
          type: string
    ServerOwner:
      description: The member who owns a personal server.
      type: object
      properties:
        id:
          description: Agent Auth principal that owns the server.
          type: string
          format: uuid
        ls_user_id:
          description: LangSmith user bound to the principal, when there is one.
          type: string
          format: uuid
    ServerOwnerType:
      description: >-
        Who registered the server. langsmith: a LangSmith built-in integration.
        workspace: an MCP server the workspace registered.
      type: string
      enum:
        - langsmith
        - workspace
    ServerScope:
      description: >-
        Who can see a registered server. workspace: the whole workspace.
        personal: only the user who registered it.
      type: string
      enum:
        - workspace
        - personal
    BuiltinTool:
      description: A tool a built-in integration offers.
      type: object
      properties:
        display_name:
          description: User-facing tool name.
          type: string
        name:
          description: Tool name on the integration.
          type: string
        scopes:
          description: OAuth scopes the tool needs.
          type: array
          items:
            type: string
    ToolGatewayProblemKit:
      description: A tool kit that blocks a change.
      type: object
      properties:
        id:
          description: Tool kit ID.
          type: string
          format: uuid
        name:
          description: Tool kit name.
          type: string
    ToolGatewayProblemServer:
      description: A linked server whose tool name prefix overlaps another linked server's.
      type: object
      properties:
        builtin_server_key:
          description: Built-in the tools come from.
          type: string
        mcp_name_prefix:
          description: Start of each tool's mcp_name the link would use.
          type: string
          example: langsmith
        server_id:
          description: MCP server the tools come from.
          type: string
    SecretField:
      description: One header value you supply for a secret connection.
      type: object
      properties:
        injection:
          description: Header destination for this value.
          allOf:
            - $ref: '#/components/schemas/SecretInjection'
        name:
          description: Name clients use in the credential fields object.
          type: string
    ServerHeader:
      description: >-
        A header sent with the OAuth token on every call. The value is never
        returned.
      type: object
      properties:
        name:
          description: >-
            HTTP header name. Authorization, MCP protocol, and connection
            headers are not allowed.
          type: string
        value:
          description: Header value. Required when creating the server; never returned.
          type: string
    OAuthSetup:
      description: >-
        Settings a workspace admin uses to register an OAuth app with the
        provider of a built-in integration.
      type: object
      properties:
        authorization_url:
          description: Provider's OAuth authorization endpoint.
          type: string
        callback_url:
          description: Redirect URL you enter in the provider's app settings.
          type: string
        configured:
          description: >-
            Whether the organization app is available. Set only with
            organization_app.
          type: boolean
        oauth_provider_id:
          description: The workspace's registered app. Absent until an admin registers one.
          type: string
          format: uuid
        organization_app:
          description: >-
            The organization app this built-in signs in with, such as google,
            when an organization admin registers the app instead of a workspace
            admin. Manage it with the built-in OAuth apps API.
          type: string
        pkce:
          description: Whether the flow uses PKCE.
          type: boolean
        provider_slug:
          description: OAuth provider slug for the app.
          type: string
        revocation_url:
          description: Provider's OAuth token revocation endpoint, when it has one.
          type: string
        scopes:
          description: OAuth scopes the app requests.
          type: array
          items:
            type: string
        token_endpoint_auth_method:
          description: >-
            How the app authenticates to the token endpoint, such as
            client_secret_basic.
          type: string
        token_url:
          description: Provider's OAuth token endpoint.
          type: string
    ConnectionType:
      description: >-
        How Tool Gateway authenticates to the upstream server. none: a public
        server that needs no credential. oauth: each user's OAuth access token.
        secret: header values, such as an API key, that each user stores.
      type: string
      enum:
        - none
        - oauth
        - secret
    SecretInjection:
      description: >-
        The upstream request header, or for an OpenAPI server the query
        parameter, that receives a secret value.
      type: object
      properties:
        name:
          description: Upstream HTTP header name, or query parameter name.
          type: string
        prefix:
          description: >-
            Bearer, only on an OpenAPI server's Authorization header: people
            enter just the token, and it is sent as "Bearer <token>". Omit
            otherwise.
          type: string
          enum:
            - Bearer
        type:
          description: 'Injection method: header, or query for an OpenAPI server.'
          enum:
            - header
            - query
          allOf:
            - $ref: '#/components/schemas/InjectionType'
    InjectionType:
      description: >-
        How a secret value is applied on an upstream request. header: sent as an
        HTTP request header. query: sent as a query string parameter, only for
        OpenAPI servers.
      type: string
      enum:
        - header
        - query
  securitySchemes:
    API Key:
      description: >-
        Personal or workspace LangSmith API key. Personal keys identify the
        user. Workspace keys are limited to server listing and MCP calls and
        must also supply the end user's OIDC token or X-LangSmith-Identity.
      type: apiKey
      name: X-Api-Key
      in: header
    Tenant ID:
      description: >-
        Workspace UUID. This header selects a workspace; it does not
        authenticate the caller.
      type: apiKey
      name: X-Tenant-Id
      in: header
    Bearer Auth:
      description: >-
        Send `Bearer {token}`. The token may be issued by LangSmith or by the
        workspace's linked identity provider. A linked-provider token can
        authenticate MCP calls by itself, or identify the end user when paired
        with a workspace API key.
      type: apiKey
      name: Authorization
      in: header

````
