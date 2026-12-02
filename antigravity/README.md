# Google Antigravity

Docs followed: https://antigravity.google/docs/build-plugins and https://antigravity.google/docs/mcp

- A plugin needs `plugin.json` at the plugin root, with `name` (lowercase kebab-case); the Marketplace also requires `displayName`, `description`, `version`, `logo` and `author`. Files [`plugin.json`](../plugin.json) and [`mcp_config.json`](../mcp_config.json) at this repo's root follow that layout.
- Remote MCP servers must use Streamable HTTP and are set with `serverUrl`. `httpUrl` is not supported. Capital Copilot supports OAuth discovery and dynamic client registration, so no `oauth` block or client secret is needed.
- Validate: `agy plugin validate --strict .`
- Install locally from a clone: `agy plugin install .`

## Marketplace

Submission is through Google's partner intake form (https://forms.gle/2EX5RFYPoJe1UgxR9), which is partner-gated and needs a person's Google sign-in. Until it is accepted, use the GitHub install: clone this repository and run `agy plugin install .`, or add the MCP server by hand with `serverUrl` `https://api.capitalcopilot.io/claude`. (The plugin docs describe GitHub distribution but give no GitHub-specific install command.)
