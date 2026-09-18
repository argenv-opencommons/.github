# 2026-09-18 15:30 — Profile Badges, Pages, and Dependabot

## What changed here

Added the same badge row from `argenv`'s own README to this repo's
`profile/README.md` (the org's public GitHub profile page) — CI,
crates.io, docs.rs, license, and a new "contract API — live" badge.
Purely a profile-page change; no project-local implementation detail
here, that lives in `argenv`'s own `brainstorms/` folder as usual.

## Cross-reference: what made the API badge accurate

The API badge only makes sense because GitHub Pages was fixed this
session — it had never been enabled (confirmed via a `404` on the
Pages API, matching the `NEXT STEP` comment already sitting in
`publish-api.yml` since it was written). Fixed via the Pages API
directly, then verified by actually dispatching the workflow and
confirming the site serves (`HTTP 200` on
`https://argenv-opencommons.github.io/argenv/`), not just from the
settings change. Full detail in `argenv`'s own backlog: [GitHub Pages,
Dependabot, and Badge Fixes](https://github.com/argenv-opencommons/argenv/blob/main/brainstorms/2026-09-18%2015-00%20—%20GitHub%20Pages%2C%20Dependabot%2C%20and%20Badge%20Fixes.md).

Also added there, not here: `.github/dependabot.yml` for `argenv`
(weekly cargo + github-actions updates, same grouping convention as
`sync-mesh-core`).

## A mistake worth cross-referencing too

That same backlog entry documents a real slip: its own first version
landed via a direct push to `argenv`'s `main`, bypassing that repo's
branch protection (admin-scoped token, `enforce_admins: false`).
Caught and corrected through a proper follow-up PR rather than
silently left as-is. Doesn't apply to *this* repo — `.github` has no
branch protection, direct pushes here are the established convention,
same as `sync-dot-mesh/.github` — but noted here too since it's the
kind of thing worth remembering next time work touches a protected
repo.
