# Claude

**claude.ai / Claude Desktop, custom connector (recommended):** Settings, Connectors, Add custom connector, URL `https://api.capitalcopilot.io/claude`, then sign in to Capital Copilot in the browser window.

**Claude Desktop config file (via `mcp-remote`):** merge [`claude_desktop_config.json`](claude_desktop_config.json) into your `claude_desktop_config.json` and restart Claude Desktop.

**Claude Code:** `claude mcp add --transport http capital-copilot https://api.capitalcopilot.io/claude`
