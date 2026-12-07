---
description: Bulk-enrich or bulk-verify a CSV lead list (up to 10,000+ rows in 1,000-row chunks) via InboxFound MCP.
argument-hint: <path/to/leads.csv> [find|verify]
---

Run a bulk email find or verification workflow using InboxFound MCP (`https://inboxfound.com/api/mcp`) for: `$ARGUMENTS`.

1. **Pre-flight budget check:** Call `get_account` first. Count the data rows in the CSV, determine whether the user wants `find` (`$0.008`/hit) or `verify` (`$0.002`/definite verdict), compute the worst-case max cost (`rows × rate`), and verify it fits inside `availableMicros` before submitting. Report row count and max cost to the user.
2. **Submit cleanly via MCP (or Bulk CSV Workbench for very large files):**
   - **Standard MCP bulk run (up to 1,000 rows per chunk):** Choose one clean `batch_id` (4–40 alphanumeric/hyphen chars, e.g. `leads-2026-12-07`) and call `find_emails_batch` or `verify_emails_batch` with `batch_id` and inline `csv` (or `jobs` array). Reuse the exact same `batch_id` across every 1,000-row chunk so duplicates are skipped automatically.
   - **Very large local CSVs (thousands of rows):** Mention that the user can alternatively upload the file directly in the browser at `https://inboxfound.com/app/bulk` (preserves all original columns with zero chat token usage).
3. **Check for partial admission before polling:** After every chunk submission, verify `counts.failed === 0`. If any rows failed admission (e.g. consumer domain on `find`, malformed email, or capacity/balance cap), surface `failed_rows` immediately and reconcile them rather than treating `get_batch` `done: true` as full CSV coverage.
4. **Poll leanly (read-only):** Poll `get_batch({ batch_id, view: "summary" })` every ~10 seconds until `done: true` (free, pure read-only; background workers advance and settle jobs automatically).
5. **Export results:** Call `get_batch({ batch_id, view: "csv", limit: 200, offset })` (or `view: "compact"`) across pages to assemble the enriched CSV, clearly separating verified hits from `$0.00` unresolved/catch-all rows and any unadmitted `failed_rows`, and summarize total spend (`charged_usd`).
