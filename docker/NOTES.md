# Docker catalog notes

- Files here map to `servers/capital-copilot/` in `docker/mcp-registry`: `server.yaml`, `tools.json` (always `[]` for remote servers) and `readme.md` (documentation link, required).
- Licence: the registry's CONTRIBUTING asks that "the license of your MCP Server allows people to consume it (MIT or Apache 2 are great, GPL is not)". The remote `server.yaml` schema has no licence field, and no `source` or `image` block applies to a remote server. Capital Copilot's server is hosted and proprietary; the only licensed artefact is this wrapper repository (MIT). Contributions to the registry are MIT-licensed.
- No `oauth` block: Docker documents only the PAT-style provider/secret pattern, and Capital Copilot signs users in with OAuth 2.1 dynamic client registration (no token to paste). Docker does not document DCR for remote servers; say so if the reviewers ask.
