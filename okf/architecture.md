---
type: Architecture
description: Structure and runtime flow of copy-email-links.user.js.
tags: [userscript, clipboard, mailto]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

The repo is one file, `copy-email-links.user.js` (version 0.1.3). It runs on `*://*/*` at `document-end`.

## Parts

- Metadata block: grants `GM_registerMenuCommand`, `GM_getValue`, `GM_setValue`. Update and download URLs point to the `main` branch raw file.
- Settings: `showToast` (true), `colorMode` (`dark`), `stripParams` (true). Stored with `GM_setValue`. Each menu toggle reloads the page.
- `extractEmail(href)`: removes `mailto:`, drops the query when `stripParams` is on, then runs `decodeURIComponent`.
- `copyToClipboard(text)`: tries `navigator.clipboard.writeText`. On failure it uses a hidden textarea and `document.execCommand('copy')`.
- `showToast(email)`: one shared fixed div with inline styles and max z-index. It hides after 2.5 s. New copies reset the timer.
- Click listener: capture phase on `document`. It skips modifier clicks, finds `a[href^="mailto:" i]` with `closest()`, then prevents default and stops propagation.

If the copy fails, it logs `[copy-email-links] clipboard copy failed for` to the console.
