---
description: Bulk-enrich or bulk-verify a CSV lead list (up to 10,000+ rows in 1,000-row chunks) via InboxFound MCP.
argument-hint: <path/to/leads.csv> [find|verify]
---

Run a bulk email find or verification workflow using InboxFound MCP (`https://inboxfound.com/api/mcp`) for: `$ARGUMENTS`.

1. **Pre-flight budget check:** Call `get_account` first. Count the data rows in the CSV, determine whether the user wants `find` (`$0.008`/hit) or `verify` (`$0.002`/definite verdict), compute the worst-case max cost (`rows × rate`), and verify it fits inside `availableMicros` before submitting. Report row count and max cost to the user.
2. **Choose the right transport for file size:**
   - **Small CSVs (≤ 50 rows) or OAuth-only MCP sessions:** Choose one clean `batch_id` (4–40 alphanumeric/hyphen chars, e.g. `leads-2026-12-07`) and submit via `find_emails_batch` or `verify_emails_batch` in chunks of up to 1,000 rows using the exact same `batch_id` on every chunk.
   - **Large local CSVs (> 50 rows) when `INBOXFOUND_API_KEY` is configured:** Prefer submitting directly from disk via a short local script (`curl` / `node` / `python`) against `POST https://inboxfound.com/api/v1/find/batch` or `POST https://inboxfound.com/api/v1/verify/batch` (up to 1,000 rows/request with stable deterministic per-row `key` values) and polling `POST /api/v1/jobs/batch`, avoiding unnecessary LLM output tokens. Never echo or log `$INBOXFOUND_API_KEY`.
3. **Check for partial admission before polling:** After every chunk submission, verify zero rows failed admission — `counts.failed === 0` on MCP responses, or every `results[i].error === null` on REST `/api/v1/{find,verify}/batch` responses. If any rows failed admission (e.g. consumer domain on `find`, malformed email, or capacity/balance cap), surface those rows (`failed_rows` on MCP / `results[].error` on REST) immediately and reconcile them rather than treating `get_batch` `done: true` as full CSV coverage.
4. **Poll leanly (read-only):** Poll `get_batch({ batch_id, view: "summary" })` every ~10 seconds until `done: true` (free, pure read-only; background workers advance and settle jobs automatically).
5. **Export results:** Call `get_batch({ batch_id, view: "csv", limit: 200, offset })` (or `view: "compact"`) across pages to assemble the enriched CSV, clearly separating verified hits from `$0.00` unresolved/catch-all rows and any unadmitted `failed_rows`, and summarize total spend (`charged_usd`).
