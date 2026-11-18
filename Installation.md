# Installation

Fjordbook runs locally over stdio. You need Node.js 18.17 or newer, a Fiken personal API token (**Profile → API → Personal tokens**), and the company slug from `https://fiken.no/company/YOUR-SLUG/...`.

Add this server to your MCP client:

```json
{
  "mcpServers": {
    "fjordbook": {
      "command": "npx",
      "args": ["-y", "fjordbook-mcp@2.0.0"],
      "env": {
        "FIKEN_API_TOKEN": "your-personal-token-here",
        "FIKEN_COMPANY_SLUG": "your-company-slug"
      }
    }
  }
}
```

Restart the client and ask it to list your Fiken contacts or identify your Fiken user. Draft-only access is enabled by default.

For Claude Desktop, save the JSON in `claude_desktop_config.json` (macOS: `~/Library/Application Support/Claude/`; Windows: `%APPDATA%\Claude\`). For Cursor, use `~/.cursor/mcp.json` or the project's `.cursor/mcp.json`.

For Claude Code:

```bash
claude mcp add fjordbook \
  --env FIKEN_API_TOKEN=your-personal-token-here \
  --env FIKEN_COMPANY_SLUG=your-company-slug \
  -- npx -y fjordbook-mcp@2.0.0
```

On Windows, if `npx` is not found, configure `"command": "cmd"` and `"args": ["/c", "npx", "-y", "fjordbook-mcp@2.0.0"]`.

Keep your token private. It can reach every company your Fiken user can access, so set `FIKEN_COMPANY_SLUG` to the intended company. See the [full installation guide](https://github.com/robertxxiv/fjordbook-mcp/blob/main/docs/installation.md) for troubleshooting.
