# InboxFound — MCP Server, Claude Plugin & Agent Skill

Live-checked B2B work email finder and verifier built for **Claude Code**, **Claude.ai**, **ChatGPT Apps / Connectors**, **Cursor**, **Codex**, and APIs.

- **Hosted Streamable HTTP MCP:** `https://inboxfound.com/api/mcp`
- **Authentication:** One-click **OAuth 2.1** (PKCE S256, rotating `refresh_token`, `offline_access`, RFC 9728 / RFC 8414 discovery) or `Authorization: Bearer YOUR_API_KEY`
- **Pricing:** `$0.008` per qualified find · `$0.002` per definite verify · **`$0.00`** on `not_found`, unresolved `catch_all`, `unknown`, and `incomplete` · catch-all profile matching included at no surcharge · **500 verified finds free** (no card, no subscriptions, credits never expire)
- **Spend Safety:** Pure prepaid balance (`Auto top-up` off by default) + deterministic idempotent retries (`$0.00` on replay)

Website: [inboxfound.com](https://inboxfound.com) · Docs: [docs.inboxfound.com](https://docs.inboxfound.com) · Agent Playbook: [`/skill.md`](https://inboxfound.com/skill.md) · OpenAPI 3.1: [`/openapi.yaml`](https://inboxfound.com/openapi.yaml)

---

## Install & Connect

### Claude Code Plugin (MCP + Skill + Slash Commands)
Includes the hosted OAuth 2.1 MCP server, the full InboxFound agent skill, and `/inboxfound:find-email`, `/inboxfound:verify-email`, and `/inboxfound:enrich-csv` commands:
```bash
/plugin marketplace add NewBizBot/inboxfound
/plugin install inboxfound@inboxfound
```

### Claude Code (Standalone MCP — One-Click OAuth 2.1)
```bash
claude mcp add --transport http inboxfound https://inboxfound.com/api/mcp
```

### Claude.ai & Claude Desktop (Custom Connector)
Add a remote MCP connector under **Settings → Connectors** pointing to:
```text
https://inboxfound.com/api/mcp
```
Click **Connect** and sign in with InboxFound via OAuth 2.1 (no API key needed).

### ChatGPT (Apps / Custom MCP Connector)
In ChatGPT (**Settings → Connectors / Apps → Create**), add a remote MCP server pointing to:
```text
https://inboxfound.com/api/mcp
```
Choose **OAuth** authentication (InboxFound supports OAuth 2.1, PKCE S256, Dynamic Client Registration, `offline_access`, and `refresh_token` rotation).

### Cursor (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "inboxfound": {
      "url": "https://inboxfound.com/api/mcp"
    }
  }
}
```

### OpenAI Codex CLI
```bash
codex mcp add inboxfound --url https://inboxfound.com/api/mcp
codex mcp login inboxfound
```

### Agent Skill (`skills.sh` / Claude Code / Cursor / Codex / OpenClaw)
```bash
npx skills add NewBizBot/inboxfound
```

---

## MCP Tools (8)

| Tool | Cost | Description |
| --- | --- | --- |
| `get_account` | Free | Live USD balance (micro-dollars), per-find/verify rates, lookup estimates, scopes, and Auto top-up state. |
| `find_email` | `$0.008` if `found`, else `$0` | Find and live-verify a work email from `name` + bare company `domain`. |
| `verify_email` | `$0.002` if `valid`/`invalid`, else `$0` | Verify an email live against its mail host, including catch-all profile linkage at no surcharge. |
| `find_emails_batch` | Same per hit | Bulk-admit up to **1,000 rows/call** via JSON `jobs` or inline `csv` (optional per-row keys, shared `batch_id` across 1,000-row chunks, auto-compact summary >50 rows). |
| `verify_emails_batch` | Same per hit | Bulk-admit up to **1,000 emails/call** via JSON `jobs`, headered CSV, or newline-separated email lists. |
| `get_batch` | Free (read-only) | Track aggregate progress and export paginated JSON or formula-safe CSV by `batch_id`. |
| `list_batches` | Free (read-only) | List recent bulk batches with counts and spend to resume runs across conversations. |
| `get_jobs` | Free (read-only) | Read 1–100 job UUIDs in one call while background workers advance and settle jobs automatically. |

---

## Claude Code Slash Commands

- `/inboxfound:find-email <Full Name> <company.com>` — Pre-flight budget check + live work-email discovery & verification.
- `/inboxfound:verify-email <email@company.com>` — Live mail-host verification with catch-all profile proof.
- `/inboxfound:enrich-csv <path/to/leads.csv> [find|verify]` — Upfront max-cost preview + 1,000-row chunked batch submission + clean CSV export.

---

## Machine-Readable Discovery

- **Official MCP Registry:** `com.inboxfound/mcp` (`https://registry.modelcontextprotocol.io/v0/servers?search=inboxfound`)
- **MCP Server Card:** `https://inboxfound.com/.well-known/mcp/server-card.json`
- **OAuth Protected Resource Metadata (RFC 9728):** `https://inboxfound.com/.well-known/oauth-protected-resource/api/mcp`
- **OAuth Authorization Server Metadata (RFC 8414):** `https://inboxfound.com/.well-known/oauth-authorization-server`
- **Agent Playbook (`SKILL.md`):** `https://inboxfound.com/skill.md`
- **LLM Index:** `https://inboxfound.com/llms.txt`
- **REST OpenAPI 3.1 Spec:** `https://inboxfound.com/openapi.yaml`

---

## Data Sources, Legal Basis & Opt-Out

- **Data Sources:** InboxFound does not maintain or sell a static directory or scraped database of personal contacts. On each user-initiated B2B lookup, InboxFound generates standard corporate email pattern candidates from the name and company domain supplied by the caller and verifies deliverability in real time against public DNS/MX records, receiving mail-server (SMTP) responses (without sending email), and public business-domain/profile records used to confirm catch-all corporate addresses. Customer lookup inputs are never sold or shared with data brokers.
- **Legal Basis:** InboxFound processes B2B contact lookup inputs strictly on behalf of the requesting customer as a data processor (under contract performance, GDPR Art. 6(1)(b), for operating the customer's job history and legitimate interest, GDPR Art. 6(1)(f), for B2B professional email deliverability verification). Short-lived technical DNS/mail-host caches are used only to avoid duplicate probes and respect mail-server rate limits. Callers are responsible for ensuring an appropriate lawful basis and compliance with applicable privacy and anti-spam laws (GDPR, CCPA/CPRA, CAN-SPAM, PECR) before contacting any returned business address.
- **Opt-Out & Removal:** Any individual who wishes to have their business email address or domain deleted from stored job records or suppressed from future InboxFound lookup results may request removal at any time by emailing **`jarvis@newbizbot.ai`** with the subject **`Opt-Out / Data Removal Request`** and the email address or domain to suppress. Verified removal and opt-out requests are honored promptly at no cost.

---

## Support & Security

- Contact, opt-out, & privacy inquiries: `jarvis@newbizbot.ai`
- Privacy Policy: [inboxfound.com/privacy](https://inboxfound.com/privacy)
- Terms of Service: [inboxfound.com/terms](https://inboxfound.com/terms)
