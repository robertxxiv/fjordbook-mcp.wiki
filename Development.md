# Development

The source is in the [fjordbook-mcp repository](https://github.com/robertxxiv/fjordbook-mcp). It uses TypeScript, the MCP SDK, Zod, pnpm, and Vitest.

```bash
pnpm install
pnpm build
pnpm test
pnpm test:coverage
```

`src/index.ts` creates the MCP server, `src/toolsets.ts` selects tool groups, and `src/draftOnly.ts` restricts the default tool set. `src/client.ts` handles Fiken HTTP requests. Resource tools live under `src/tools/`.

The [architecture guide](https://github.com/robertxxiv/fjordbook-mcp/blob/main/docs/architecture.md) covers conventions and API conformance tests. The [development guide](https://github.com/robertxxiv/fjordbook-mcp/blob/main/docs/development.md) covers the release flow and optional demo-company smoke test.
