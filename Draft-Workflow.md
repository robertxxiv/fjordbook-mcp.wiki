# Draft workflow

With `FIKEN_DRAFT_ONLY` unset or set to `true`, the server exposes read tools, draft creation and update tools, and draft attachment uploads. An operator can review and finalize those drafts in the Fiken interface.

The agent cannot use this server to finalize drafts, send invoices or offers, post journal entries, create payments, or delete records while draft-only mode is enabled. For example, it can call `fiken_create_purchase_draft` but not `fiken_create_purchase_from_draft`.

To expose all Fiken API tools for a trusted workflow, set `FIKEN_DRAFT_ONLY=false` in the MCP server's environment and restart the client. Set it back to `true` or remove it to restore draft-only access.

This setting limits this MCP server instance. It does not change permissions in Fiken itself. The Fiken operator can still finalize drafts there.
