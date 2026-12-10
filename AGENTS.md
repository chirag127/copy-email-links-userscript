# copy-email-links

A single-file userscript. When you click a `mailto:` link, it copies the
email address to the clipboard instead of opening the OS mail client, and
shows a short toast. It replaces the closed-source "Copy email links" Chrome
extension. It runs in Tampermonkey, Violentmonkey and ScriptCat.

This repo is a child of the `chirag127/userscripts` collection
(`scripts/copy-email-links/`). It owns its own history.

## Layout

| Path | Purpose |
| --- | --- |
| `copy-email-links.user.js` | The whole userscript: metadata, settings, click handler, toast |
| `okf/` | OKF v0.3 knowledge bundle |
| `README.md` | User docs: install, behavior, settings, privacy |
| `LICENSE` | MIT |

## Commands

There is no package manifest, build step, CI or automated test suite.

Syntax check (the only automated check):

```sh
node --check copy-email-links.user.js
```

Healthy output: nothing, exit code 0.

Manual test: install the script in a userscript manager, click a `mailto:`
link, check the toast `📋 someone@example.com copied to clipboard`, then
paste and confirm the bare address.

The parent collection repo (`chirag127/userscripts`) validates metadata
and builds the catalog with `pnpm run validate`, `pnpm test`, `pnpm run build`
and `pnpm run lint`.

## Constraints

- Keep it one plain JavaScript file with no dependencies and no build.
- No network requests, telemetry or analytics.
- Settings live in `GM_getValue` / `GM_setValue` and are toggled only from
  the userscript manager menu. Do not add floating launchers or panels.
- Modifier clicks (Ctrl, Cmd, Shift, Alt) must keep the browser default.
- Bump `@version` on every behavior change. `@updateURL` and `@downloadURL`
  point to the raw file on `main`, so pushing to `main` ships the update.
- Keep toast styles inline so host CSS cannot break them.
- Commit on `main` with the noreply identity. This repo is public: scan for
  secrets and private paths before pushing.

## Knowledge

Read [okf/index.md](okf/index.md) for architecture, commands and decisions.
