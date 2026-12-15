---
name: inboxfound
description: Find and live-verify B2B work emails via the connected InboxFound MCP server. Use when enriching leads, finding work emails from names and company domains, or verifying email lists before outbound sending.
version: 1.0.3
---

# InboxFound Playbook

Use InboxFound to find work emails from a full name and bare company domain, and to verify mailboxes live against the receiving mail server (including catch-all identity checks at no surcharge).

## 1. Authentication & Secret Hygiene

- Authenticate via OAuth 2.1 when connecting the InboxFound MCP server.
- Never echo, print, commit, or paste raw API keys or bearer tokens into chat messages, logs, or project files.
- Users can manage or revoke connected clients and scoped API keys from their InboxFound account Keys dashboard.

## 2. Available MCP Tools

- `get_account` (free): live balance, rates, estimates, scopes, and Auto top-up status
- `find_email`: `{ name, domain, idempotency_key? }`
- `verify_email`: `{ email, idempotency_key? }`
- `find_emails_batch`: `{ jobs?: [{ name, domain, key? }], csv?: "...", batch_id?, compact? }` (up to 1,000 rows per call; share one `batch_id` across chunks for larger lists; above 50 rows returns a compact summary automatically)
- `verify_emails_batch`: `{ jobs?: [{ email, key? }], csv?: "...", batch_id?, compact? }` (up to 1,000 rows per call; accepts CSV or newline-separated emails; above 50 rows returns a compact summary automatically)
- `get_batch` (free, read-only): `{ batch_id, operation?, view?: "summary" | "compact" | "csv" | "full", status_filter?, limit?, offset? }` — tracks progress across the entire batch and exports paginated JSON or formula-safe CSV
- `list_batches` (free, read-only): `{ operation?, limit? }` — lists recent batches so runs can be resumed across conversations
- `get_jobs` (free, read-only): `{ ids: [...] }` (1 to 100 UUIDs; pure read-only status lookup while jobs settle automatically in the background)

## 3. Mandatory Pre-Flight & Budget Safety

1. **Always call `get_account` first.** Confirm the connected authorization has the needed scope (`find` or `verify`) and inspect `availableMicros` and `rates` (1,000,000 micros equals one USD).
   - Standard rates: Find = `$0.008` (8,000 micros), Verify = `$0.002` (2,000 micros).
2. **Before submitting a list or CSV**, calculate the worst-case cost (`rows * rate`) and confirm it fits within `availableMicros`. Report row count and maximum cost to the user first.
3. While `autoTopUpEnabled` is `false`, spend is strictly capped by `availableMicros`.

## 4. Idempotency Rules (Never Double-Charge on Retries)

- Explicit idempotency keys accept 16 to 100 alphanumeric, underscore, or hyphen characters.
- For large lists or repeatable runs, choose a stable per-row key before submitting and reuse the exact same key on timeout or retry so the original job replays at `$0.00`.
- Never reuse the same key for a different input (`409 idempotency_conflict`).
- When explicit keys are omitted on single calls or batch rows, InboxFound automatically derives deterministic per-UTC-day keys (with a 10-minute lookback past midnight UTC) so retries do not double-charge.
- For multi-chunk bulk lists exceeding 1,000 rows, choose one stable `batch_id` (4 to 40 alphanumeric or hyphen characters, such as `q4-leads-dec15`) and reuse it across every 1,000-row chunk for automatic deduplication and single-handle tracking via `get_batch`.

## 5. Async Execution & Polling Cadence

- Every lookup is asynchronous. Single and batch calls dispatch immediately (batches eagerly dispatch up to 40 rows on submit) and return durable job IDs or a `batch_id`. **A pending (`queued` or `running`) return is normal, not an error.**
- For single lookups or explicit-key batches, poll pending jobs via `get_jobs` (up to 100 IDs per call, read-only) every **8 to 10 seconds** while background workers advance and settle jobs automatically.
- For bulk runs with a `batch_id`, check that the admission response reports zero failed rows before relying on `get_batch` completion, then poll `get_batch({ batch_id, view: "summary" })` every **8 to 10 seconds** (free, pure read-only, minimal tokens). Once `done` is `true`, fetch results with `view: "compact"` or `view: "csv"` (paginated up to 200 rows per page, with optional `status_filter`). Use `list_batches` to locate prior runs in a fresh conversation.
- Stop polling when `execution_state` is:
  - `complete`: read the returned `result` and `billing` (`charged` or `released`)
  - `incomplete`: stage timed out or failed; `billing` is `released` (`$0.00`)
  - `review`: parked for operator review; **stop polling and never resubmit**

## 6. Result Decision Table

### Verify operation
| `status` | `billing` | Meaning & Action |
|---|---|---|
| `valid` | `charged` | Accepted by live mail server (or `reason: "profile_linked"` on a catch-all). Usable; inspect `role`, `free`, and `disposable` flags. |
| `invalid` | `charged` | Rejected by mail server or domain has no MX. Exclude from sending. |
| `catch_all` | `released` (`$0`) | Domain accepts every address and no profile matched. Do not treat as verified; do not guess. |
| `unknown` | `released` (`$0`) | Greylisted, policy-blocked, or inconclusive. Only retry later if `retryable` is `true`. |

### Find operation
| `status` | `billing` | Meaning & Action |
|---|---|---|
| `found` | `charged` | One candidate qualified. Check `confidence` (`high`, `medium`, `low`) and `mailbox` validity before sending. |
| `not_found` | `released` (`$0`) | All candidate patterns rejected. Do not fabricate an address. |
| `unknown` | `released` (`$0`) | Ambiguous, catch-all unconfirmed, or host unavailable. Never treat as proof the person has no email. |

## 7. Error Recovery

- `401 valid_api_key_required` or `invalid_or_revoked_key`: Re-authorize via OAuth or check active credentials in the InboxFound Keys dashboard.
- `402 insufficient_funds`: Stop submitting, inform the owner to add prepaid credit in the InboxFound Billing dashboard, then resume using the saved keys.
- `403 key_scope_denied`: Check `get_account` scopes; re-authorize with `find` or `verify` permissions as needed.
- `409 idempotency_conflict`: Key was already bound to different input; inspect saved state before minting a new key.
- `429 rate_limit_exceeded`: Honor `retry_after_seconds` and retry with the same key.
- `personal_provider_find_not_supported`: `find_email` requires a corporate company domain rather than a free consumer webmail domain.

## 8. Scope Boundaries & Data Handling

- InboxFound handles B2B work email finding, email verification, bulk batch lookups, and read-only balance checks only. It does not send emails, modify billing or payment methods, buy credits, or delete CRM records.
- **Data sources:** Live deliverability checks against public DNS/MX records, receiving mail-server SMTP responses (no emails sent), and public business-domain and profile records for catch-all confirmation — not a static scraped contact database or data broker list.
- **Legal basis:** Processes user-supplied B2B inputs on behalf of the customer under contract performance (GDPR Art. 6(1)(b)) and B2B legitimate interest (GDPR Art. 6(1)(f)) for email deliverability verification; customers remain responsible for lawful outreach compliance.
- **Opt-out & removal:** Listed individuals can request deletion and suppression of their business email or domain at any time through InboxFound support and the opt-out process described in the Privacy Policy.
