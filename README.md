# PageAnchor Remote MCP Server

**[Website](https://pageanchor.app)** · **[Browser Verifier](https://pageanchor.app)** · **Transport:** Streamable HTTP (`POST /mcp`) · **Free Tier:** 50 archives/mo (no card)

**Verifiable web page receipts for AI agents and automated audits.**

PageAnchor captures public pages in headless Chromium as an anonymous visitor and seals the bundle (`HTML`, `PNG`, `PDF`, `evidence.json`) with SHA-256 hashes and an RFC 3161 timestamp from FreeTSA (when available), so any reviewer or auditor can verify it in the browser or offline without trusting our servers.

- **Web App & Browser Verifier:** https://pageanchor.app
- **Remote MCP Endpoint:** `https://pageanchor.app` (`POST`, Streamable HTTP, JSON-RPC 2.0)

---

## Why PageAnchor?

- **Immutable versions:** Live pages change or disappear after an agent reads them; PageAnchor stores versioned snapshots (`?c=1`, `?c=2`).
- **Compact context:** Instead of flooding the LLM window with raw HTML or PNG bytes, it returns a small JSON receipt (`id`, `manifest_sha256`, verification links).
- **Tamper-evident bundle:** Every artifact is hashed in `manifest.json` and sealed with an external RFC 3161 timestamp.
- **No vendor lock-in:** Verify any ZIP in the browser at `/verify` or locally via `openssl`.

---

## Quick Setup

1. Create a free account at **https://pageanchor.app** (no credit card required) and generate an API key (`pk_...`).
2. Add the remote server to your MCP client:

### Claude Code CLI

```bash
claude mcp add --transport http pageanchor https://pageanchor.app \
  --header "Authorization: Bearer YOUR_PAGEANCHOR_API_KEY"
```

### Cursor / Windsurf / JSON Config

```json
{
  "mcpServers": {
    "pageanchor": {
      "url": "https://pageanchor.app",
      "headers": {
        "Authorization": "Bearer YOUR_PAGEANCHOR_API_KEY"
      }
    }
  }
}
```

---

## Tools (9 Total)

### Verifiable Receipts & Audit

- **`capture_verifiable_snapshot`** — Captures a public URL and returns a compact receipt.
  - `url` (`string`, required): Public `http://` or `https://` URL.
  - `wait_seconds` (`integer`, `0..25`, default `20`): Wait time before returning queued status.
  - `public` (`boolean`, default `false`): Set `true` to allow anyone with the link to view and verify.
  - `idempotency_key` (`string`, optional, `8..128` chars): Safe retries and polling without duplicate quota usage.
- **`verify_snapshot`** — Checks bundle integrity (`manifest_match`, `files_match`) and RFC 3161 timestamp status (`id` string required, `version` integer `>= 1` required).
- **`verify_hash`** — Checks if a `manifest_sha256` hash matches a stored snapshot.

### Archiving, Reading & Change Tracking

- **`archive_url`** — Saves a public URL into an immutable versioned snapshot.
- **`get_archive`** — Returns metadata and artifact download links.
- **`get_text`** / **`get_markdown`** — Extracts clean text or Markdown from a snapshot.
- **`diff_versions`** / **`get_changes`** — Compares two versions and lists tracked page changes.

---

## Offline Verification

Every evidence ZIP archive includes `document.html`, `screenshot.png`, `page.pdf`, `evidence.json`, `manifest.json`, `timestamp.tsr`, and `tsa.crt`. Verify locally without trusting PageAnchor:

```bash
openssl ts -verify -token_in -data manifest.json -in timestamp.tsr -CAfile tsa.crt
```

Or drag and drop any ZIP into **https://pageanchor.app** (no account required).

---

## Plans & Limits

- **Free (€0, no credit card):** 50 archives/month (up to 5 versions per archive), 2 GiB storage, 15 req/min, full REST API & Remote MCP access, 1 monitored page (daily).
- **Pro (€8.99/mo or €89.90/yr):** Unlimited archives, 100 GiB storage, 60 req/min, webhooks, up to 20 monitored pages (hourly+).

---

## Honest Limitations

- **Public pages only:** Captures public HTTP(S) URLs as an anonymous visitor; does not bypass logins, paywalls, or CAPTCHAs.
- **Cryptographic scope:** SHA-256 and RFC 3161 prove bundle integrity and timestamp from capture time, not origin server identity.
- **Auth:** Uses `Authorization: Bearer pk_...` API keys (no OAuth flow).
