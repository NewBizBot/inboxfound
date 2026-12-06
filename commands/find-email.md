---
description: Find and live-verify a B2B work email from a person's full name and company domain via InboxFound.
argument-hint: <Full Name> <company.com>
---

Find a live-verified B2B work email using the InboxFound MCP server (`https://inboxfound.com/api/mcp`) for: `$ARGUMENTS`.

1. Call `get_account` first to confirm active balance and `find` scope.
2. Parse the person's full name and bare company domain (strip `https://`, `www.`, and paths). If a consumer domain like `gmail.com` is supplied, explain that `find_email` requires a company domain and offer `verify_email` instead.
3. Call `find_email({ name, domain })`.
4. If `execution_state` is `queued` or `running`, poll `get_jobs({ ids: [job.id] })` every ~10 seconds until `complete`, `incomplete`, or `review` (never resubmit a job in `review`).
5. Report the final address, `status`, `confidence`, `mailbox`, `provider`, and exact `billing` / charge (`$0.008` if `found`, `$0.00` otherwise).
