# InboxFound — MCP Server & Agent Skill

Live-checked B2B work email finder and verifier built for AI agents and APIs.

- **Hosted Streamable HTTP MCP:** `https://inboxfound.com/api/mcp`
- **Authentication:** One-click **OAuth 2.1** (PKCE S256, RFC 9728 / RFC 8414) or `Authorization: Bearer $INBOXFOUND_API_KEY`
- **Pricing:** `$0.008` per qualified find · `$0.002` per definite verify · **`$0.00`** on `not_found`, unresolved `catch_all`, `unknown`, and `incomplete` · catch-all profile matching included at no surcharge · **500 verified finds free** (no card, no subscriptions, credits never expire)
- **Spend Safety:** Pure prepaid balance (`Auto top-up` off by default) + deterministic idempotent retries (`$0.00` on replay)

Website: [inboxfound.com](https://inboxfound.com) · Docs: [docs.inboxfound.com](https://docs.inboxfound.com) · Agent Playbook: [`/skill.md`](https://inboxfound.com/skill.md) · OpenAPI 3.1: [`/openapi.yaml`](https://inboxfound.com/openapi.yaml)

---

## Quick Connect (No Local Install Required)

### Claude Code (One-Click OAuth 2.1)
```bash
claude mcp add --transport http inboxfound https://inboxfound.com/api/mcp
```

### Claude Code (Headless / CI API Key)
```bash
claude mcp add --transport http --scope project inboxfound https://inboxfound.com/api/mcp \
  --header 'Authorization: Bearer ${INBOXFOUND_API_KEY}'
```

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

### Claude.ai / Claude Desktop / ChatGPT Connectors
Add a custom remote MCP connector pointing to:
```text
https://inboxfound.com/api/mcp
```
Sign in with InboxFound via OAuth 2.1 when prompted (no manual API key needed).

### OpenAI Codex CLI
```bash
codex mcp add inboxfound --url https://inboxfound.com/api/mcp --bearer-token-env-var INBOXFOUND_API_KEY
```

### Install the Agent Skill (`skills.sh` / Claude Code / Cursor / Codex / OpenClaw)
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
| `get_batch` | Free | Track aggregate progress, advance up to 40 pending jobs, and export paginated JSON or formula-safe CSV by `batch_id`. |
| `list_batches` | Free | List recent bulk batches with counts and spend to resume runs across conversations. |
| `get_jobs` | Free | Read 1–100 job UUIDs in one call and advance up to 40 pending jobs. |

---

## Example Agent Prompt

> "Check my InboxFound balance first, then find live-verified work emails for these 250 prospects using `find_emails_batch`, poll `get_batch` until complete, and export only verified hits as CSV (skip unconfirmed catch-alls)."

---

## Machine-Readable Discovery

- **MCP Server Card:** `https://inboxfound.com/.well-known/mcp/server-card.json`
- **OAuth Protected Resource Metadata (RFC 9728):** `https://inboxfound.com/.well-known/oauth-protected-resource/api/mcp`
- **OAuth Authorization Server Metadata (RFC 8414):** `https://inboxfound.com/.well-known/oauth-authorization-server`
- **Agent Playbook (`SKILL.md`):** `https://inboxfound.com/skill.md`
- **LLM Index:** `https://inboxfound.com/llms.txt`
- **REST OpenAPI 3.1 Spec:** `https://inboxfound.com/openapi.yaml`

---

## Support & Security

- Contact & privacy inquiries: `jarvis@newbizbot.ai`
- Privacy Policy: [inboxfound.com/privacy](https://inboxfound.com/privacy)
- Terms of Service: [inboxfound.com/terms](https://inboxfound.com/terms)
