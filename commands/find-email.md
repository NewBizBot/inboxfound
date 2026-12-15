---
description: Find and live-verify a B2B work email from a person's full name and company domain via InboxFound.
argument-hint: Full Name and company domain
---

Find a live-verified B2B work email using the connected InboxFound MCP server for the person and company domain supplied by the user.

1. Call `get_account` first to confirm active balance and `find` scope.
2. Parse the person's full name and bare company domain (strip URL schemes, subdomains such as www, and path segments). If a free consumer webmail domain is supplied, explain that `find_email` requires a company domain and offer `verify_email` instead.
3. Call `find_email({ name, domain })`.
4. If `execution_state` is `queued` or `running`, poll `get_jobs` with the returned job ID every ~10 seconds until `complete`, `incomplete`, or `review` (never resubmit a job in `review`).
5. Report the final address, `status`, `confidence`, `mailbox`, `provider`, and exact `billing` and charge (`$0.008` if `found`, `$0.00` otherwise).
