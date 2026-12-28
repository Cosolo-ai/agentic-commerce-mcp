# Install SellPixel MCP

Remote Streamable HTTP MCP server with OAuth 2.1 browser sign-in. No API key or local install is required.

- **Endpoint:** `https://sell.loudpixel.ai/mcp`
- **Transport:** Streamable HTTP (`http`)
- **Authentication:** OAuth 2.1 + PKCE `S256`

## Claude Code
```bash
claude mcp add --transport http sellpixel https://sell.loudpixel.ai/mcp
```

## Cursor / VS Code / Windsurf / Claude Desktop (`mcp.json`)
```json
{
  "mcpServers": {
    "sellpixel": {
      "url": "https://sell.loudpixel.ai/mcp"
    }
  }
}
```

## Verify setup
After connecting and signing in via the browser prompt, call `commerce_rules` or `commerce_check` on your shop URL.
