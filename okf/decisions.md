---
type: Reference
description: Design and safety decisions evident in the userscript and AGENTS.md.
tags: [userscript, decisions, safety]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- **API, not DOM clicks.** All reads and unfollows call Instagram web endpoints with the page session.
- **Dry run before real run.** Analyse, Dry run, then one `confirm()` gate the unfollow.
- **Hard cap.** The selection is sliced to the cap. Default 50.
- **Whitelist.** Whitelisted users are filtered out before the cap is applied.
- **Pacing.** 3 workers, 150-400 ms jitter, 429 back-off. This lowers the risk of an action block.
- **One file, no dependencies.** No bundler or npm.
- **Persisted settings.** Cap, whitelist, and panel geometry use `GM_getValue`/`GM_setValue`.
- **One script file.** Installs and updates use `ig-unfollow-nonfollowers.user.js`. The identical `-userscript.user.js` copy was removed 2026-12-10.
