# PageAnchor Remote MCP Server

**Verifiable web receipts for AI agents and automated audits.**

[Website](https://pageanchor.app) · [Browser verifier](https://pageanchor.app/verify) · [MCP endpoint](https://pageanchor.app/mcp)

## Why PageAnchor?

- **Immutable versions:** keep a snapshot even if the original page changes or disappears.
- **Compact responses:** get structured results without flooding the LLM context with megabytes of page text.
- **Cryptographic evidence:** SHA-256 hashes and an RFC 3161 timestamp from FreeTSA.
- **Independent verification:** check a receipt without relying on PageAnchor’s server.

## Quick Setup

Connect to the remote Streamable HTTP endpoint using your PageAnchor API key (`pk_…`).

### Claude Code CLI

```sh
claude mcp add --transport http pageanchor https://pageanchor.app/mcp \
  --header "Authorization: Bearer pk_YOUR_API_KEY"
```

### Cursor / Windsurf

Add this to your MCP configuration, replacing `pk_YOUR_API_KEY` with your API key:

```json
{
  "mcpServers": {
    "pageanchor": {
      "url": "https://pageanchor.app/mcp",
      "headers": {
        "Authorization": "Bearer pk_YOUR_API_KEY"
      }
    }
  }
}
```

## Tools

All nine tools accept an object of parameters and reject unknown fields.

### Verifiable snapshots and checks

| Tool | Parameters | Description |
|---|---|---|
| `capture_verifiable_snapshot` | `url` (string, required; public HTTP/HTTPS), `wait_seconds` (integer `0..25`, optional; default `20`), `idempotency_key` (string matching `^[A-Za-z0-9._:-]{8,128}$`, optional; UUID generated if omitted), `public` (boolean, optional; default `false`) | Capture a page and return a verifiable receipt or an idempotency key. Snapshots are private by default; set `public: true` to make one accessible by link. |
| `verify_snapshot` | `id` (string, required), `version` (integer `≥ 1`, required) | Verify the integrity and timestamp of a version in your own archive. The package is assembled by the server; external URLs and uploaded ZIP files are not accepted. |
| `verify_hash` | `sha256` (string, required; 64 hexadecimal characters) | Look up which copy, version, and timestamp a file hash matches. This public lookup does not read your archives or consume archive quota. |

### Archive tools

| Tool | Parameters | Description |
|---|---|---|
| `archive_url` | `url` (string, required; HTTP/HTTPS), `idempotency_key` (string, optional; 8–128 characters), `wait_seconds` (integer `0–60`, optional) | Create an archive. With `wait_seconds`, wait for the copy to be ready. |
| `get_archive` | `id` (string, required) | Get archive status, title, capture time, hashes, timestamp status, and file links. |
| `get_text` | `id` (string, required) | Retrieve the archived page text as `text/plain`. |
| `get_markdown` | `id` (string, required) | Retrieve the archived page as Markdown. |
| `diff_versions` | `id` (string, required), `from` (integer `≥ 1`, optional), `to` (integer `≥ 2`, optional) | Get a text diff between two versions. |
| `get_changes` | `id` (string, required) | Get the version feed with timestamps, `textHash`, `manifestHash`, and timestamp moments. |

## Offline Verification

A proof package ZIP can include:

- `README.txt` — verification instructions
- `verify.sh` — runs both checks with `sh verify.sh`
- `manifest.json` — URL, capture time, and file SHA-256 values
- `document.html` — captured page
- `page.pdf` — PDF copy
- `screenshot.png` — when the capture produced a PNG
- `evidence.json` — when evidence was collected
- `text.txt` — when text is included in the manifest or a `text_key` exists
- `timestamp.tsr` — when a timestamp was issued
- `tsa.crt` — included with `timestamp.tsr` when a TSA certificate is configured
- `timestamp.ots` — when a second OpenTimestamps anchor exists

To verify the RFC 3161 timestamp with OpenSSL, run this exact command from the extracted package directory:

```sh
openssl ts -verify -token_in -data manifest.json -in timestamp.tsr -CAfile tsa.crt
```

A successful check prints `Verification: OK` and exits with code `0`. The package’s `timestamp.tsr`, `manifest.json`, and `tsa.crt` filenames must remain unchanged.

You can also use the [browser verifier](https://pageanchor.app/verify).

## Plans & Limits

| Plan | Price | Archives | Storage | Rate limit | Features |
|---|---:|---:|---:|---:|---|
| **Free** | €0, no card required | 50/month | 2 GiB | 15 requests/min | REST API and Remote MCP |
| **Pro** | €8.99/month or €89.90/year | Unlimited | 100 GiB | 60 requests/min | Monitoring and webhooks |

## Honest Limitations

- PageAnchor archives public pages only. It does not bypass logins, paywalls, or CAPTCHAs.
- Cryptographic verification proves the integrity of the proof package and its capture timestamp; it does not prove the authenticity of the source server.
- Authentication uses a Bearer API key. OAuth is not supported.
