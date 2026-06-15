# Runbook: Public Hosted Gecko Wiki

Purpose: publish the repo-native `wiki/` as a stable web URL that can be handed to GPT-5.5 Pro / ChatGPT voice chats so they can quickly orient on Gecko without needing local filesystem access.

## Current target

Canonical source remains repo-local:

```text
/Users/oc/Documents/code/gecko-save-state-2026-04-05-1529/wiki/
```

The hosted copy is a read-only mirror for external model consultation. Do not make the hosted site the source of truth.

## Public/private boundary

Before publishing, audit the wiki for:

- secrets, API keys, tokens, passwords
- private email addresses or account identifiers
- private Tailscale/local URLs that should not be public
- absolute local paths that are harmless for agents but unnecessary for public readers
- paid-service account details or billing data

The current wiki scaffold is intended as operational orientation, not source-code exfiltration. Do **not** publish full source files, generated reports, private logs, `.env` files, or raw build artifacts.

## Recommended publishing model

Use a static site mirror:

1. Keep Markdown in `wiki/` as canonical.
2. Build a static/public copy from `wiki/`.
3. Deploy only the static/public copy to the hosting provider.
4. Share the public `HOME` URL with GPT-5.5 Pro.

For GPT/ChatGPT browsing reliability, prefer plain server-rendered HTML or direct raw Markdown URLs over heavy client-side apps. Avoid requiring login if the goal is to let ChatGPT fetch it during voice chat; authenticated pages often fail in model browsers.

## URL shape

Ideal public URLs:

```text
https://<domain>/gecko/
https://<domain>/gecko/HOME.html
https://<domain>/gecko/wiki/HOME.md
```

If multiple project wikis are hosted, use:

```text
https://<domain>/projects/gecko/
https://<domain>/projects/yugioh-goat/
```

## Hosting provider requirements

The paid hosting service only needs one of these:

- static file hosting, or
- a simple web root over SFTP/SSH, or
- Git-backed static deploys, or
- any Node/Python app host that can serve static files.

Do not choose a database-backed CMS for this. The wiki should stay repo-native and generated from Markdown.

## Deployment checklist

1. Refresh repo-local wiki pages from current docs/specs.
2. Run a public-content audit.
3. Generate static/public copy.
4. Upload/deploy to hosting provider.
5. Open the public URL from a clean browser/session.
6. Ask GPT-5.5 Pro to summarize `HOME` + `agents/orientation` from the public URL as a smoke test.
7. Record the final public URL in this file and in `wiki/HOME.md`.

## Hosted URL

Not set yet. Email/Gmail access is currently blocked by a passkey prompt, so the paid hosting provider has not been identified.

Once the provider is known, add:

```text
Provider: <name>
Dashboard: <dashboard URL>
Public Gecko Wiki: <public URL>
Deploy method: <SFTP/Git/static upload/etc.>
```
