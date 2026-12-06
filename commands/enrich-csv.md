---
description: Bulk-enrich or bulk-verify a CSV lead list (up to 10,000+ rows in 1,000-row chunks) via InboxFound MCP.
argument-hint: <path/to/leads.csv> [find|verify]
---

Run a bulk email find or verification workflow using InboxFound MCP (`https://inboxfound.com/api/mcp`) for: `$ARGUMENTS`.

1. **Pre-flight budget check:** Call `get_account` first. Count the data rows in the CSV, determine whether the user wants `find` (`$0.008`/hit) or `verify` (`$0.002`/definite verdict), compute the worst-case max cost (`rows × rate`), and verify it fits inside `availableMicros` before submitting. Report row count and max cost to the user.
2. **Submit in chunks of up to 1,000 rows:** Choose one clean `batch_id` (4–40 alphanumeric/hyphen chars, e.g. `leads-2026-12-06`) and call `find_emails_batch` or `verify_emails_batch` with `batch_id` and inline `csv` (or `jobs` array). Reuse the exact same `batch_id` across every 1,000-row chunk so duplicates are skipped automatically.
3. **Poll leanly:** Poll `get_batch({ batch_id, view: "summary" })` every ~10 seconds until `done: true` (each poll advances up to 40 pending jobs while keeping token usage minimal).
4. **Export results:** Call `get_batch({ batch_id, view: "csv", limit: 200, offset })` (or `view: "compact"`) across pages to assemble the enriched CSV, clearly separating verified hits from `$0.00` unresolved/catch-all rows, and summarize total spend (`charged_usd`).
