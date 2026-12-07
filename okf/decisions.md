---
type: Reference
description: Design decisions evident in the userscript code and README.
tags: [decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Userscript instead of an extension: cross-browser, auditable, auto-updates via `@updateURL`. It replaces the closed-source "Copy email links" Chrome extension.
- Capture-phase listener: runs before host-page handlers that may call `stopPropagation()`.
- Modifier clicks pass through: Ctrl, Cmd, Shift or Alt keeps the browser default.
- Strip query by default: only the bare address is copied unless `stripParams` is off.
- Inline toast styles: host CSS cannot break the toast.
- Reload on toggle: menu labels and settings refresh at once.
- No network requests or telemetry.
