# Configuration

Set these variables in the MCP client's server `env` block:

| Variable | Default | Purpose |
| --- | --- | --- |
| `FIKEN_API_TOKEN` | Required | Personal token from Fiken. |
| `FIKEN_COMPANY_SLUG` | Required | The company this server instance uses. |
| `FIKEN_DRAFT_ONLY` | `true` | Read and draft preparation tools only. Set `false` for the full API. |
| `FIKEN_TOOLSETS` | All toolsets | Comma-separated groups to expose; `user` is always included. |
| `FIKEN_TIMEOUT_MS` | `30000` | Request timeout in milliseconds. |
| `FIKEN_UPLOAD_ROOT` | Unset | Restrict attachment file-path uploads to this directory. |
| `FIKEN_MAX_UPLOAD_BYTES` | `26214400` | Maximum attachment size (25 MB). |

Example for an agent preparing purchase and invoice drafts:

```json
"env": {
  "FIKEN_API_TOKEN": "...",
  "FIKEN_COMPANY_SLUG": "...",
  "FIKEN_TOOLSETS": "purchases,invoices,attachments"
}
```

Valid toolset names are `user`, `accounts`, `contacts`, `invoices`, `creditNotes`, `offers`, `orderConfirmations`, `journalEntries`, `transactions`, `purchases`, `sales`, `misc`, `recurringInvoices`, `products`, `timeTracking`, and `attachments`. Restart the MCP client after changing the environment.
