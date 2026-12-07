---
type: Architecture
description: Structure and data flow of the single-file Instagram unfollow userscript.
tags: [userscript, instagram, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One IIFE in `ig-unfollow-nonfollowers.user.js`. It runs on `https://www.instagram.com/*` at `document-idle`, with `@noframes`.

## Data flow

1. `myId()` reads the `ds_user_id` cookie. Fallback: `GET /api/v1/accounts/current_user/?edit=true`.
2. `list(kind)` pages `/api/v1/friendships/<me>/following/` and `/followers/` with `count=24` and the `next_max_id` cursor. It stops at `MAX_PAGES = 200`.
3. `analyze()` loads both lists in parallel and keeps following accounts whose lowercased username is not in the followers set.
4. `dryRun()` logs the capped plan. Nothing is sent.
5. `start()` asks one `confirm()`, then runs 3 workers. Each worker POSTs `/api/v1/friendships/destroy/` with `user_id`, `_csrftoken`, `_uuid`.

## Requests

- `api()` uses `fetch` with `credentials: include` and the headers `x-ig-app-id`, `x-csrftoken`, `x-requested-with`.
- `apiRetry()` retries on 429 or 5xx. It sleeps 15-25 s between tries, 2 tries total.
- `jitter()` waits 150-400 ms between pages and between unfollows.

## Panel

- `build()` creates `#iguf-panel` and a collapse chip `#iguf-chip`.
- A `MutationObserver` re-appends the panel when Instagram replaces the body. `routeTick()` runs every 700 ms.
- Keys (ignored while typing): `Escape` hides the panel. `Alt+U` toggles it. The code checks `altKey` and `u` only, so `Alt+Shift+U` also works.
