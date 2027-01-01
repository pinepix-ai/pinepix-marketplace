# Pine Pix Plugin Marketplace

Official plugin marketplace for **Pine Pix Remote MCP** (`https://api.pinepixai.com/mcp`) — zero-install AI image and video creation with OAuth 2.1 authorization, live model discovery, pre-generation credit quoting, and server-side credit-ceiling protection.

## Quick Install in Codex

```bash
codex plugin marketplace add https://github.com/pinepix-ai/pinepix-marketplace.git --ref main
codex plugin add pinepix-remote@pinepix-remote
```

Start a new Codex task and complete the OAuth 2.1 sign-in prompt to connect your Pine Pix account.

## Direct Remote MCP Configuration

For Claude, Cursor, Antigravity, WorkBuddy, or any standard MCP Streamable HTTP client:

```json
{
  "mcpServers": {
    "pinepix": {
      "url": "https://api.pinepixai.com/mcp",
      "scopes": [
        "account:read",
        "media:read",
        "media:write",
        "project:read",
        "project:write"
      ]
    }
  }
}
```

Need full local file upload, multi-episode drama Markdown/JSON sync, FFmpeg stitching, or FlowCanvas draft layout? Use the single-binary [Pine Pix CLI](https://github.com/pinepix-ai/pinepix-cli) or visit [https://www.pinepixai.com/mcp-cli](https://www.pinepixai.com/mcp-cli).

## License

MIT
