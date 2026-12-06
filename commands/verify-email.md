---
description: Verify one or more email addresses live against their receiving mail server via InboxFound.
argument-hint: <email@company.com>
---

Verify the supplied email address(es) live using the InboxFound MCP server (`https://inboxfound.com/api/mcp`): `$ARGUMENTS`.

1. Call `get_account` first to confirm active balance and `verify` scope.
2. For a single address, call `verify_email({ email })` and poll `get_jobs` until terminal. For multiple addresses (up to 1,000 per chunk), call `verify_emails_batch` with a shared `batch_id` and poll `get_batch({ batch_id, view: "summary" })`.
3. Present each result clearly: `status` (`valid`, `invalid`, `catch_all`, `unknown`), `reason` (highlight `profile_linked` on catch-alls), `provider`, flags (`role`, `free`, `disposable`), and exact charge (`$0.002` for definite `valid`/`invalid`, `$0.00` for unresolved `catch_all`/`unknown`/`incomplete`).
