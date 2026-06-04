---
name: pidge-share-file
description: Use pidge when a user wants to share, publish, host, send, or give someone a live URL for an HTML, Markdown, or text file such as a prototype, report, mockup, notes, demo, invoice, or generated artifact. Prefer the pidge CLI when available; otherwise use the HTTP POST upload API.
---

# Share Files with pidge

pidge turns one `.html`, `.md`/`.markdown`, or `.txt` file into a short-lived share URL. Use it when the user wants an easy link they can send to colleagues, friends, family, reviewers, or clients without setting up hosting.

## When to Use

Use this skill when:

- The user asks to share, publish, host, upload, send, or preview an HTML, Markdown, or text file.
- You have produced an HTML, Markdown, or text artifact and need to give the user a live link.
- The user wants a temporary URL for a prototype, report, mockup, notes, slide-like page, invoice, chart, or other standalone file output.

Do not use pidge for multi-file sites unless they have been bundled into one self-contained HTML file. Do not use it for long-term hosting, secret documents, or zero-knowledge storage.

## First Choice: CLI

If `pidge` is installed, prefer the CLI:

```bash
pidge page.html
pidge notes.md
pidge report.txt
pidge demo.html --time 2h
pidge notes.md --password secret
pidge slides.html -t 90m -p secret
pidge page.html --admin
pidge page.html --print url
pidge page.html --print share-url,admin-url
```

Supported input:

- `.html`: served in the pidge iframe sandbox. Inline or embed required CSS, JS, fonts, and small images when practical.
- `.md` and `.markdown`: uploaded as Markdown and displayed in a pidge-styled viewer.
- `.txt`: uploaded as plain text and displayed in a pidge-styled viewer.
- Unknown extensions are uploaded as HTML by the CLI.

Useful behavior:

- Markdown viewers can switch between rendered and raw modes in the iframe header.
- Rendered Markdown escapes raw HTML.
- Links live 24 hours by default.
- `--time` accepts durations like `2h`, `90m`, `2h30m`, or a bare number of hours.
- Maximum lifetime is 7 days.
- `--password` requires a viewer password before the page loads.
- `--admin` also prints the private admin URL.
- `--print FIELD[,FIELD...]` prints raw values only, one per line, for scripts. Supported fields are `url`/`share-url`, `admin-url`, `key`, and `expires-at`.

When scripting, prefer:

```bash
pidge page.html --print share-url
```

If you need to preserve the private admin URL for the user:

```bash
pidge page.html --print share-url,admin-url
```

Only show the share URL by default. Treat the admin URL as a bearer secret; anyone with it can change expiration/password or delete the upload.

## Installing the CLI

If `pidge` is not installed and Homebrew is available, install the formula:

```bash
brew install iiAtlas/tap/pidge
```

Use the Homebrew formula, not a cask. Unsigned cask-installed macOS binaries can trigger Gatekeeper malware verification failures.

After installation, run:

```bash
pidge --help
```

## HTTP API Fallback

Use the HTTP API when the CLI is unavailable, installation is not appropriate, or automation needs direct API control.

Upload raw content with the matching content type:

```bash
curl -sS -X POST 'https://pidge.to/api/upload?ttl=86400' \
  -H 'content-type: text/html' \
  --data-binary @page.html

curl -sS -X POST 'https://pidge.to/api/upload?ttl=86400' \
  -H 'content-type: text/markdown' \
  --data-binary @notes.md

curl -sS -X POST 'https://pidge.to/api/upload?ttl=86400' \
  -H 'content-type: text/plain' \
  --data-binary @report.txt
```

`POST /api/upload` expects file content as the raw request body, not JSON. Supported content types are `text/html`, `text/markdown`, `text/x-markdown`, and `text/plain`. Unknown or missing content types are treated as HTML. Options are query parameters:

- `ttl`: lifetime in seconds. Defaults to `86400`, minimum `60`, capped at `604800`.
- `password`: optional viewer password.

Successful responses are JSON:

```json
{
  "key": "abc234x",
  "url": "https://pidge.to/abc234x",
  "adminUrl": "https://pidge.to/abc234x/admin#token=...",
  "expiresAt": 1780590000000,
  "editToken": "..."
}
```

Return `url` to the user as the share link. Keep `adminUrl` and `editToken` private unless the user explicitly needs admin controls.

Update an existing upload:

```bash
curl -sS -X POST 'https://pidge.to/api/page/abc234x?ttl=86400' \
  -H 'content-type: text/markdown' \
  -H 'authorization: Bearer EDIT_TOKEN' \
  --data-binary @updated.md
```

Delete an upload:

```bash
curl -sS -X DELETE 'https://pidge.to/api/page/abc234x' \
  -H 'authorization: Bearer EDIT_TOKEN'
```

Change expiration or password without re-uploading the file:

```bash
curl -sS -X POST 'https://pidge.to/api/page/abc234x/settings' \
  -H 'content-type: application/json' \
  -H 'authorization: Bearer EDIT_TOKEN' \
  --data '{"ttl":86400,"password":"new-secret"}'
```

For `/api/page/:key/settings`, omit `password` to keep the current password, send a non-empty string to set or replace it, or send `null`/`""` to remove it.

## Agent Workflow

1. Make sure the artifact is a single `.html`, `.md`, `.markdown`, or `.txt` file. For HTML, inline or embed required CSS, JS, fonts, and small images when practical.
2. Check whether `pidge` exists with `command -v pidge`.
3. If installed, use the CLI. For automated parsing, use `--print share-url` or `--print share-url,admin-url`.
4. If not installed, install with Homebrew when appropriate, or use the HTTP API fallback.
5. Report the share URL, expiration, and password status. Do not expose `adminUrl` or `editToken` unless needed.
6. If the upload fails, surface the API/CLI error. Common causes are empty body, body too large, rate limiting, or a bad/missing edit token.

## Security Notes

- Uploaded content is stored server-side in plaintext until expiry or deletion.
- Passwords and edit tokens are stored as salted PBKDF2-SHA256 hashes.
- Admin URLs contain the edit token in the URL fragment and should be treated as private bearer secrets.
- HTML uploads run in the pidge iframe sandbox. Rendered Markdown escapes raw HTML.
- Expiry is automatic; expired pages stop existing.
- pidge is for temporary sharing, not permanent hosting or sensitive zero-knowledge storage.

## Public References

- Upload UI: `https://pidge.to/`
- Human explainer: `https://pidge.to/fyi`
- Agent docs: `https://pidge.to/llms.txt`
