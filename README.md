# Agentic Commerce — Shop Readiness for AI Buyers

> Make your shop sellable to AI agents: check a shop against dated commerce rules, score product catalogues, build AI channel product files, and count agent orders.

- **Endpoint:** `https://sell.loudpixel.ai/mcp` (Remote Streamable HTTP, OAuth 2.1 + PKCE `S256` + DCR/CIMD)
- **Website & Docs:** https://sell.loudpixel.ai/mcp · **Changelog:** https://sell.loudpixel.ai/changelog · **Privacy:** https://sell.loudpixel.ai/privacy · **Terms:** https://sell.loudpixel.ai/terms · **Support:** contact@cosolo.ai
- **Publisher:** Prems AI Inc., Montréal, Québec, Canada

---

## One-click install

[![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-000)](cursor://anysphere.cursor-deeplink/mcp/install?name=agentic-commerce&config=eyJ1cmwiOiJodHRwczovL3NlbGwubG91ZHBpeGVsLmFpL21jcCJ9)
[![Add to VS Code](https://img.shields.io/badge/Add_to-VS_Code-007ACC)](vscode:mcp/install?%7B%22name%22%3A%22agentic-commerce%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fsell.loudpixel.ai%2Fmcp%22%7D)

## Install by client

### Claude Code
```bash
claude mcp add --transport http agentic-commerce https://sell.loudpixel.ai/mcp
```

### Cursor / Claude Desktop / Windsurf / VS Code (`mcp.json`)
```json
{
  "mcpServers": {
    "agentic-commerce": {
      "url": "https://sell.loudpixel.ai/mcp"
    }
  }
}
```

### Gemini CLI
```bash
gemini extensions install https://github.com/Cosolo-ai/agentic-commerce-mcp
```

## Safety & billing rules
- **Zero destructive tools:** `destructiveHint: false` on all 16 verbs; never asks for shop passwords or writes directly to a live store.
- **Human-in-browser payments:** Stripe Checkout and Billing Portal links open in your browser (`who_pays: "human"`).

---

*This repository holds only the public MCP manifest and install documentation. Proprietary SaaS operated by Prems AI Inc.; no application source code is published here.*
