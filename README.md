PageAnchor Remote MCP Server

Remote Streamable HTTP MCP server for capturing independently verifiable web page receipts (HTML, PNG, PDF, evidence.json, SHA-256 manifest, and RFC 3161 timestamp from FreeTSA when available) for AI agents and automated audits.
• Website & Browser Verifier: https://pageanchor.app
• Remote MCP Endpoint: https://pageanchor.app/mcp (Streamable HTTP, JSON-RPC 2.0)

Why PageAnchor?

When a web-browsing AI agent checks pricing, terms of service, documentation, or news, plain text extraction or an unverified screenshot can be disputed once the live page changes. PageAnchor captures the public URL in headless Chromium as an anonymous visitor and seals the resulting bundle so anyone—a human reviewer, client, or auditor—can verify it in the browser or offline without trusting PageAnchor servers.

Quick Setup

1. Create a free account at pageanchor.app (no credit card required) and generate an API key (pk_...).
2. Add the remote server to your MCP client:

Claude Code CLI

bash
claude mcp add --transport http pageanchor https://pageanchor.app/mcp \
  --header "Authorization: Bearer YOUR_PAGEANCHOR_API_KEY"
Используйте код с осторожностью.

Cursor / Windsurf / JSON Config

json
{
  "mcpServers": {
    "pageanchor": {
      "url": "https://pageanchor.app/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_PAGEANCHOR_API_KEY"
      }
    }
  }
}
Используйте код с осторожностью.

Available Tools (9 total)


Verifiable Receipts & Audit

• capture_verifiable_snapshot — Captures a public HTTP(S) URL and returns a compact JSON receipt (id, version, UTC timestamp, manifest_sha256, FreeTSA status, and links) without flooding the LLM context window with raw HTML or binary files.
	• url (string, required): Public http:// or https:// URL.
	• wait_seconds (integer, 0..25, default 20): Wait time for capture completion before returning queued status.
	• public (boolean, default false): Set true to make the snapshot and verification link accessible to anyone with the URL.
	• idempotency_key (string, optional, 8..128 chars): Safely retry or poll queued captures without duplicate quota usage.
• verify_snapshot — Verifies package integrity (manifest_match, files_match) and RFC 3161 timestamp status for an existing snapshot (id string required, version integer >= 1 required).
• verify_hash — Checks whether a given manifest_sha256 hash matches a known snapshot record.

Archiving, Reading & Change Tracking

• archive_url — Saves a public URL into an immutable versioned snapshot.
• get_archive — Retrieves metadata and artifact links for a saved snapshot.
• get_text / get_markdown — Extracts clean text or Markdown from a captured snapshot for agent consumption.
• diff_versions / get_changes — Compares snapshot versions and inspects tracked page changes over time.

Offline Verification (Without PageAnchor)

Every evidence ZIP package contains document.html, screenshot.png, page.pdf, evidence.json, manifest.json, timestamp.tsr, and tsa.crt. Anyone can verify the timestamp locally using standard OpenSSL:
bash
openssl ts -verify -token_in -data manifest.json -in timestamp.tsr -CAfile tsa.crt
Используйте код с осторожностью.
You can also drag and drop any ZIP package into the browser verifier at pageanchor.app/verify (works without an account).

Plans & Limits

• Free (€0, no credit card): 50 archives/month (up to 5 versions per archive), 2 GiB storage, 15 requests/min, full REST API & Remote MCP access.
• Pro (€8.99/mo or €89.90/yr): Unlimited archives, 100 GiB storage, 60 requests/min, webhooks, and scheduled page monitoring.

Scope & Honest Limitations

• Captures public HTTP(S) pages only as an anonymous visitor. Does not bypass login walls, paywalls, or CAPTCHAs.
• Proves package integrity and timestamp from the moment of capture; does not prove origin server authenticity.
• No OAuth flow (uses Authorization: Bearer pk_... API keys).
