---
title: "Create or replace a tool kit"
description: "Creates a tool kit under the kit_id you choose, or replaces the one you already have under it, so repeating the same request gives the same tool kit. The body is the whole tool kit, as for create..."
source: "https://docs.langchain.com/langsmith/tool-gateway-api/exposing-tools/create-or-replace-a-tool-kit"
category: "docs"
tags: [docs, langsmith, tool-gateway-api, exposing-tools, create-or-replace-a-tool-kit]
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

# Create or replace a tool kit

> Creates a tool kit under the kit_id you choose, or replaces the one you already have under it, so repeating the same request gives the same tool kit. The body is the whole tool kit, as for create; omitted fields take their defaults. Requires tool-kits:create or mcp-servers:create to create a workspace kit and tool-kits:update or mcp-servers:update to replace one, or mcp-servers:create-personal or mcp-servers:create for a personal kit (scope personal). Call as yourself. A tool kit keeps its scope. Tool kit IDs are unique across all workspaces, so choose a kit_id for each workspace, not one ID for all. Returns 409 if the kit_id is in use by a tool kit you can't see.

## OpenAPI

**/langsmith/tool-gateway-openapi.json put /v1/managed-tools/kits/{kit_id}**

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
  /v1/managed-tools/kits/{kit_id}:
    put:
      tags:
        - Exposing tools
      summary: Create or replace a tool kit
      description: >-
        Creates a tool kit under the kit_id you choose, or replaces the one you
        already have under it, so repeating the same request gives the same tool
        kit. The body is the whole tool kit, as for create; omitted fields take
        their defaults. Requires tool-kits:create or mcp-servers:create to
        create a workspace kit and tool-kits:update or mcp-servers:update to
        replace one, or mcp-servers:create-personal or mcp-servers:create for a
        personal kit (scope personal). Call as yourself. A tool kit keeps its
        scope. Tool kit IDs are unique across all workspaces, so choose a kit_id
        for each workspace, not one ID for all. Returns 409 if the kit_id is in
        use by a tool kit you can't see.
      operationId: replaceManagedToolsKit
      parameters:
        - description: Tool kit ID
          name: kit_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateToolKitRequest'
        description: Tool kit
      responses:
        '200':
          description: Tool kit replaced.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ToolKit'
            application/problem+json:
              schema:
                $ref: '#/components/schemas/ToolKit'
        '201':
          description: Tool kit created.
          headers:
            Location:
              description: Path of the created tool kit
              schema:
                type: string
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ToolKit'
            application/problem+json:
              schema:
                $ref: '#/components/schemas/ToolKit'
        '400':
          description: Invalid request or tool link.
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
        '409':
          description: >-
            The name is taken, the kit_id is in use, or the scope differs from
            the tool kit's.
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
        '503':
          description: Built-ins are temporarily unavailable.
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
    CreateToolKitRequest:
      description: A new tool kit.
      type: object
      required:
        - name
      properties:
        connection_policy:
          description: >-
            ALLOW_PARTIAL, the default and only supported policy, lists the
            kit's

            tools, including those of servers the caller has not connected when
            their

            definitions are known; calling one asks the caller to connect it.
          enum:
            - ALLOW_PARTIAL
          allOf:
            - $ref: '#/components/schemas/ConnectionPolicy'
        description:
          description: What the tool kit is for, up to 4096 characters.
          type: string
          maxLength: 4096
          example: Linear and Notion tools for the support agent
        name:
          description: Name you give the tool kit, up to 256 characters.
          type: string
          maxLength: 256
          example: Support agent
        scope:
          description: >-
            workspace, the default, is visible to the whole workspace and links
            only

            workspace servers and built-ins. personal is visible only to the
            caller

            and may also link the caller's personal servers. Scope cannot change

            after creation.
          enum:
            - personal
            - workspace
          allOf:
            - $ref: '#/components/schemas/ToolKitScope'
        servers:
          description: >-
            Servers and built-ins to link whole, so the tool kit serves every
            tool

            they list, including tools they add later. A tool also in tools
            keeps

            that link's name and title.
          type: array
          maxItems: 1000
          items:
            $ref: '#/components/schemas/ToolKitServerLink'
        tools:
          description: >-
            Tools selected from registered servers or built-in integrations.
            Send

            tools, servers, or both.
          type: array
          maxItems: 10000
          items:
            $ref: '#/components/schemas/ToolKitToolLink'
    ToolKit:
      description: >-
        A tool kit: selected tools from one or more servers, exposed through one
        MCP endpoint.
      type: object
      properties:
        connection_policy:
          description: >-
            ALLOW_PARTIAL lists the kit's tools, including those of servers the
            caller

            has not connected when their definitions are known; calling one asks
            the

            caller to connect it.
          enum:
            - ALLOW_PARTIAL
          allOf:
            - $ref: '#/components/schemas/ConnectionPolicy'
        created_at:
          description: When the tool kit was created.
          type: string
        created_by:
          description: LangSmith user who created the tool kit.
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
        description:
          description: What the tool kit is for.
          type: string
        id:
          description: Tool kit ID.
          type: string
          format: uuid
        mcp_path:
          description: Streamable HTTP endpoint for this tool kit.
          type: string
        name:
          description: Tool kit name.
          type: string
          example: Support agent
        scope:
          description: 'Who can see the tool kit: the whole workspace, or only its owner.'
          enum:
            - personal
            - workspace
          allOf:
            - $ref: '#/components/schemas/ToolKitScope'
        server_count:
          description: >-
            Number of MCP servers and built-ins the selected tools and linked
            servers come from.
          type: integer
        servers:
          description: Servers and built-ins linked whole. Omitted from list responses.
          type: array
          items:
            $ref: '#/components/schemas/ToolKitLinkedServer'
        source_servers:
          description: >-
            MCP servers and built-ins the selected tools and linked servers come
            from.
          type: array
          items:
            $ref: '#/components/schemas/ToolKitSourceServer'
        tool_count:
          description: >-
            Number of selected tools, not counting tools of servers linked
            whole.
          type: integer
        tools:
          description: Selected tools. Omitted from list responses.
          type: array
          items:
            $ref: '#/components/schemas/ToolKitTool'
        updated_at:
          description: When the tool kit last changed.
          type: string
        updated_by:
          description: LangSmith user who last changed the tool kit.
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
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
    ConnectionPolicy:
      description: >-
        How a tool kit handles servers the caller has not connected.
        ALLOW_PARTIAL, the only policy: the tool kit lists all of its tools, and
        calling one that needs a credential asks the caller to connect it.
      type: string
      enum:
        - ALLOW_PARTIAL
    ToolKitScope:
      description: >-
        Who can see a tool kit. workspace: the whole workspace; links only
        workspace servers and built-ins. personal: only its owner; may also link
        the owner's personal servers.
      type: string
      enum:
        - workspace
        - personal
    ToolKitServerLink:
      description: >-
        Every tool of one registered server or built-in, including tools it adds
        later. Set exactly one of server_id and builtin_server_key.
      type: object
      properties:
        builtin_server_key:
          description: LangSmith built-in integration to link.
          type: string
          example: parallel
        exclude_tools:
          description: Tool names on the source server to leave out, up to 100.
          type: array
          maxItems: 100
          items:
            type: string
          example:
            - delete_issue
        server_id:
          description: >-
            Registered server to link: a workspace server, or, in a personal
            tool

            kit, one of the caller's personal servers.
          type: string
    ToolKitToolLink:
      description: >-
        One tool to add to a tool kit, from a registered server or a built-in
        integration. Set exactly one of server_id and builtin_server_key.
      type: object
      required:
        - tool_name
      properties:
        builtin_server_key:
          description: LangSmith built-in integration to select from.
          type: string
          example: parallel
        exposed_name:
          description: Display title you give the tool. It does not change the tool's name.
          type: string
          maxLength: 128
          example: List Linear issues
        server_id:
          description: >-
            Registered server to select from: a workspace server, or, in a
            personal

            tool kit, one of the caller's personal servers.
          type: string
        tool_name:
          description: Original tool name on the source server.
          type: string
          maxLength: 128
          example: list_issues
    ToolKitLinkedServer:
      description: >-
        A server or built-in whose every tool is in the tool kit, except
        excluded ones.
      type: object
      properties:
        builtin_server_key:
          description: Built-in the tools come from.
          type: string
        exclude_tools:
          description: Tool names left out.
          type: array
          items:
            type: string
        mcp_name_prefix:
          description: >-
            Start of each tool's mcp_name: <mcp_name_prefix>_<tool>. Fixed when
            the server is linked.
          type: string
          example: linear
        server_id:
          description: MCP server the tools come from.
          type: string
    ToolKitSourceServer:
      description: An MCP server or built-in a tool kit's tools come from.
      type: object
      properties:
        builtin_server_key:
          description: Built-in the tools come from.
          type: string
        server_id:
          description: MCP server the tools come from.
          type: string
          format: uuid
    ToolKitTool:
      description: One tool selected in a tool kit.
      type: object
      required:
        - mcp_name
      properties:
        builtin_server_key:
          description: Built-in the tool comes from.
          type: string
        exposed_name:
          description: Display title for the tool. It does not change mcp_name.
          type: string
        mcp_name:
          description: >-
            Name you send in tools/call: <server>_<tool>, or
            langsmith_<key>_<tool> for a built-in, fixed when the tool is added.
          type: string
          example: linear_list_issues
        server_id:
          description: MCP server the tool comes from.
          type: string
        tool_name:
          description: Original tool name on the source server.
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
