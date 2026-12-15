# InboxFound — Live B2B Email Finder & Verifier

Live-checked B2B work email finder and verifier for Claude with one-click OAuth 2.1 authentication, catch-all profile verification, and bulk batch processing up to 1,000 rows per call.

- **Authentication:** One-click **OAuth 2.1** sign-in with PKCE and rotating refresh tokens (no manual API key required).
- **Pricing:** `$0.008` per qualified find · `$0.002` per definite verification · **`$0.00`** on `not_found`, unresolved `catch_all`, `unknown`, and `incomplete` · catch-all profile matching included at no surcharge · **`$0.25` free starting credit** (up to 31 verified finds or 125 verifications, no credit card, no subscriptions, credits never expire).
- **Spend Safety:** Pure prepaid wallet balance (`Auto top-up` off by default) plus deterministic idempotent retries (`$0.00` on replay).

[Website](https://inboxfound.com) · [Documentation](https://docs.inboxfound.com) · [Privacy Policy](https://inboxfound.com/privacy) · [Terms of Service](https://inboxfound.com/terms)

---

## Connect in Claude

Enable the InboxFound plugin in Claude and sign in with your InboxFound account via OAuth 2.1 when prompted. Manage or revoke connected clients anytime from the [InboxFound Keys dashboard](https://inboxfound.com/app/keys).

---

## MCP Tools (8)

| Tool | Cost | Description |
| --- | --- | --- |
| `get_account` | Free | Live USD balance (micro-dollars), per-find and per-verify rates, lookup estimates, scopes, and Auto top-up state. |
| `find_email` | `$0.008` if `found`, else `$0` | Find and live-verify a work email from a full name and company domain. |
| `verify_email` | `$0.002` if `valid` or `invalid`, else `$0` | Verify an email live against its receiving mail host, including catch-all profile linkage at no surcharge. |
| `find_emails_batch` | Same per hit | Bulk-admit up to **1,000 rows per call** via JSON `jobs` or inline CSV (optional per-row keys, shared `batch_id` across 1,000-row chunks, automatic compact summary above 50 rows). |
| `verify_emails_batch` | Same per hit | Bulk-admit up to **1,000 emails per call** via JSON `jobs`, headered CSV, or newline-separated lists. |
| `get_batch` | Free (read-only) | Track aggregate progress and export paginated JSON or formula-safe CSV by `batch_id`. |
| `list_batches` | Free (read-only) | List recent bulk batches with counts and spend to resume runs across conversations. |
| `get_jobs` | Free (read-only) | Read 1 to 100 job UUIDs in one call while background workers advance and settle jobs automatically. |

---

## Included Commands

- **Find Email** — Pre-flight balance check followed by live work-email discovery and verification for a person and company domain.
- **Verify Email** — Live mail-host verification with catch-all profile proof for one or more email addresses.
- **Enrich CSV** — Upfront worst-case cost preview, chunked batch submission up to 1,000 rows per call, read-only polling, and clean CSV export.

---

## Data Sources, Legal Basis & Opt-Out

- **Data Sources:** InboxFound does not maintain or sell a static directory or scraped database of personal contacts. On each user-initiated B2B lookup, InboxFound generates standard corporate email pattern candidates from the name and company domain supplied by the caller and verifies deliverability in real time against public DNS/MX records, receiving mail-server (SMTP) responses (without sending email), and public business-domain and profile records used to confirm catch-all corporate addresses. Customer lookup inputs are never sold or shared with data brokers.
- **Legal Basis:** InboxFound processes B2B contact lookup inputs strictly on behalf of the requesting customer as a data processor (under contract performance, GDPR Art. 6(1)(b), for operating the customer's job history and legitimate interest, GDPR Art. 6(1)(f), for B2B professional email deliverability verification). Short-lived technical DNS and mail-host caches are used only to avoid duplicate probes and respect mail-server rate limits. Callers are responsible for ensuring an appropriate lawful basis and compliance with applicable privacy and anti-spam laws (GDPR, CCPA/CPRA, CAN-SPAM, PECR) before contacting any returned business address.
- **Opt-Out & Removal:** Any individual who wishes to have their business email address or domain deleted from stored job records or suppressed from future InboxFound lookup results may request removal at any time via the [InboxFound Privacy & Opt-Out page](https://inboxfound.com/privacy) or by emailing `jarvis@newbizbot.ai` with the subject `Opt-Out / Data Removal Request` and the email address or domain to suppress. Verified removal and opt-out requests are honored promptly at no cost.

---

## Support & Policies

- Contact, opt-out, and privacy inquiries: `jarvis@newbizbot.ai`
- [Privacy Policy](https://inboxfound.com/privacy)
- [Terms of Service](https://inboxfound.com/terms)
