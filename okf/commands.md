---
type: Reference
description: Local commands for checking the userscript, with healthy output.
tags: [userscript, commands, verification]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

There is no build, package manager, or test suite.

## Syntax check

```bash
node --check ig-unfollow-nonfollowers.user.js
```

Healthy output: nothing printed, exit code 0. Verified 2026-12-07.

## Copy check

```bash
cmp ig-unfollow-nonfollowers.user.js ig-unfollow-nonfollowers-userscript.user.js
```

Healthy output: nothing printed, exit code 0. Verified 2026-12-07.

## Live check

`AGENTS.md` lists `sctl` page commands for a live check on instagram.com. They need a logged-in browser and are not offline. Not run here.
