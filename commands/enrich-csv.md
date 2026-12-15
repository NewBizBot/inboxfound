---
description: Bulk-enrich or bulk-verify a CSV lead list (up to 10,000+ rows in 1,000-row chunks) via InboxFound MCP.
argument-hint: CSV file path and operation (find or verify)
---

Run a bulk email find or verification workflow using the connected InboxFound MCP server for the CSV file and operation supplied by the user.

1. **Pre-flight budget check:** Call `get_account` first. Count the data rows in the CSV, determine whether the user wants `find` (`$0.008` per hit) or `verify` (`$0.002` per definite verdict), compute the worst-case max cost (`rows * rate`), and verify it fits inside `availableMicros` before submitting. Report row count and max cost to the user.
2. **Submit cleanly via MCP (or the Bulk CSV Workbench for very large files):**
   - **Standard MCP bulk run (up to 1,000 rows per chunk):** Choose one clean `batch_id` (4 to 40 alphanumeric or hyphen characters, such as `leads-2026-12-15`) and call `find_emails_batch` or `verify_emails_batch` with `batch_id` and inline `csv` (or `jobs` array). Reuse the exact same `batch_id` across every 1,000-row chunk so duplicates are skipped automatically.
   - **Very large local CSVs (thousands of rows):** Mention that the user can alternatively upload the file directly in the InboxFound Bulk CSV dashboard (preserves all original columns with zero chat token usage).
3. **Check for partial admission before polling:** After every chunk submission, verify the admission response reports zero failed rows in `counts`. If any rows failed admission (for example consumer domain on `find`, malformed email, or capacity/balance cap), surface `failed_rows` immediately and reconcile them rather than treating `get_batch` completion as full CSV coverage.
4. **Poll leanly (read-only):** Poll `get_batch({ batch_id, view: "summary" })` every ~10 seconds until `done` is `true` (free, pure read-only; background workers advance and settle jobs automatically).
5. **Export results:** Call `get_batch({ batch_id, view: "csv", limit: 200, offset })` (or `view: "compact"`) across pages to assemble the enriched CSV, clearly separating verified hits from `$0.00` unresolved or catch-all rows and any unadmitted `failed_rows`, and summarize total spend (`charged_usd`).
