# Official MCP Registry: not ready to publish

`server.json` follows https://github.com/modelcontextprotocol/registry (quickstart, "Remote-only servers").

A custom-domain namespace (`com.example/...` style, reverse-DNS of the domain) needs DNS or HTTP authentication with `mcp-publisher`. For `capitalcopilot.io` the reverse-DNS form is `io.capitalcopilot/...`. DNS auth needs a TXT record on the apex of the domain; HTTP auth needs `/.well-known/mcp-registry-auth` served at that domain. Until that proof resolves, publish is blocked. The alternative is a GitHub-auth name `io.github.Perpetuator-LLC/capital-copilot`. The repository URL and `Perpetuator-LLC` placeholders must also be filled in.
