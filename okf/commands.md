---
type: Reference
description: Commands for checking the userscript, with healthy output.
tags: [commands, checks]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

There is no package manifest, build or test suite.

## Syntax check

```sh
node --check copy-email-links.user.js
```

Healthy output: nothing, exit code 0. Verified on 2026-12-07.

## Manual test

Install the script in Tampermonkey, Violentmonkey or ScriptCat. Click a `mailto:` link. A toast like `someone@example.com copied to clipboard` appears, and paste gives the address.
