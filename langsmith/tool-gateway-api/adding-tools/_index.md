---
title: "langsmith/tool-gateway-api/adding-tools"
description: "Index of 7 pages and 0 subdirectories under langsmith/tool-gateway-api/adding-tools."
category: "index"
tags: [index, langsmith, tool-gateway-api, adding-tools]
---

# langsmith/tool-gateway-api/adding-tools

7 pages here.

## Files

- [Add an MCP server](add-an-mcp-server.md) - Registers an HTTPS MCP server that is public or uses OAuth or per-user header credentials. Requires mcp-servers:create for a workspace server (the default, visible to the workspace), or...
- [List MCP servers](list-mcp-servers.md) - Lists the workspace's MCP servers, your personal servers, and the built-ins available to the workspace, with your connection status. Requires mcp-servers:read. credential_source says whose credential...
- [Preview an OpenAPI document as tools](preview-an-openapi-document-as-tools.md) - Reads an OpenAPI 3.0 or 3.1 document, pasted or from an HTTPS URL, and lists its operations, servers, and auth options so you can pick operations. Nothing is saved; register the server with POST...
- [Remove an MCP server](remove-an-mcp-server.md) - Deletes an MCP server and its credential setup; shared OAuth connections are kept. Requires mcp-servers:delete for a workspace server. Call as yourself. Only the user who registered a personal server...
- [Remove an MCP server's uploaded logo](remove-an-mcp-servers-uploaded-logo.md) - Removes the logo a workspace member uploaded, so the server's advertised icon, if any, is shown again. Requires the same access as deleting the server.
- [Update an MCP server](update-an-mcp-server.md) - Turns a personal MCP server or built-in on or off for the whole workspace, replaces an OpenAPI server's document and operations, or replaces the OAuth scopes of a server on a shared OAuth connection...
- [Upload a logo for an MCP server](upload-a-logo-for-an-mcp-server.md) - Sets the logo shown for a registered server in place of the icon the server advertises. Upload a PNG or JPEG of at most 1 MiB and 2048 by 2048 pixels as the multipart field file; it is stored as a...
