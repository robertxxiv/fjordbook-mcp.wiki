# Fjordbook MCP

Fjordbook connects MCP clients such as Claude and Cursor to the Fiken accounting API. It is an unofficial project and is published as [`fjordbook-mcp`](https://www.npmjs.com/package/fjordbook-mcp).

**Draft-only mode is the default in version 2.0.0.** An agent can read records and prepare drafts; an operator finalizes them in Fiken. See [Draft workflow](Draft-Workflow).

## Copy this to your AI agent

> Install and configure `fjordbook-mcp@2.0.0` as a stdio MCP server for this client using `npx -y fjordbook-mcp@2.0.0`; ask me for `FIKEN_API_TOKEN` and `FIKEN_COMPANY_SLUG` through a secure method, keep draft-only mode enabled, reconnect, and verify access with `fiken_get_user`.

## Start here

- [Installation](Installation): token, company slug, and MCP client setup.
- [Draft workflow](Draft-Workflow): what an agent can do by default.
- [Configuration](Configuration): environment variables and optional full access.
- [Development](Development): source layout, tests, and releases.

The [complete tool list](https://github.com/robertxxiv/fjordbook-mcp#available-tools) is kept in the repository README.
