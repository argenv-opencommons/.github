# 2026-09-18 — CI and Release Automation, Merged

## What got built

Polished `argenv-opencommons/argenv` to the same CI/release discipline
already proven on `sync-mesh-core`, adapted to argenv's actual shape
rather than copy-pasted:

- **`git-cliff` + `release-plz`**, layered on top of the *existing*
  three CI jobs (build/test/lint, MSRV check, the independent schema
  conformance check) rather than a from-scratch pipeline. Replaced the
  old manual tag-triggered `publish-crate.yml` with an automated
  `release-plz.yml` maintaining a standing release PR (changelog +
  version bump) on every push to `main`.
- **`release-plz.toml`**: a workspace-level `publish` default — the
  `argenv` library publishes to crates.io by default, `argenv-cli`
  opts out via its own `Cargo.toml` `publish = false` — rather than a
  per-crate override. This specifically avoids the exact failure mode
  `sync-mesh-core` hit: a per-crate override there went stale the
  moment its workspace was restructured, and silently broke
  `release-plz` on two separate merges before anyone noticed.
- **PR-title enforcement** with scopes matching argenv's real module
  shape (`model`/`cli`/`contract`/`lint`/`api`/`ci`/`deps`/`release`),
  not scopes copied from a different project.
- **This `brainstorms/` folder's sibling in the `argenv` repo itself**
  (`argenv-opencommons/argenv/brainstorms/`) — the project-local log;
  this `.github` repo (created the same day) holds the org-wide
  picture instead, matching the split `sync-dot-mesh` already uses
  between its own `.github` repo and `core`'s local backlog.

Merged as [argenv PR #1](https://github.com/argenv-opencommons/argenv/pull/1)
— all four checks green before merge, following the merge-discipline
standard already established elsewhere: full CI wait every time, no
shortcuts, branch protection (squash-only, four required checks)
locked in only *after* those checks proved themselves on a real PR.

## Three real blockers found by checking `main` after merge, not just the PR

The same discipline that caught `sync-mesh-core`'s `release-plz.toml`
config drift paid off again here — the PR's own checks were all
green, but the post-merge `Release` workflow kept failing, for three
genuinely different reasons in sequence, each one only visible by
actually running the real workflow and reading its real log rather
than assuming success from local testing or a green PR:

**1. Org-level Actions policy.** `Release` failed with `GitHub Actions
is not permitted to create or approve pull requests (403)`. Root
cause: `argenv-opencommons`'s org-level Actions setting didn't allow
workflows to open PRs — exactly what `release-plz` needs to maintain
its standing release PR. Attempting the fix via the repo-level API
(`PUT .../actions/permissions/workflow`) was rejected: *"Write
permissions for workflows are disabled by the organization"* — a
repo-level setting cannot override an org-level restriction. The
token in use at the time also lacked org-admin scope to read or write
the org-level setting at all (confirmed: even a read-only call to
check the org's own setting returned `403 Resource not accessible by
personal access token"` — a fine-grained PAT's access is exactly what
was granted when it was created, not "whatever the underlying user
can do"). Resolved once the token was reissued with **Organization
permissions → Administration** granted: the org-level setting was
then flipped (`default_workflow_permissions: write`,
`can_approve_pull_request_reviews: true`) directly via the API, and
the repo-level setting (blocked earlier purely because of the org
policy) was set the same way immediately after, for defense in depth.

**2. Missing `CARGO_REGISTRY_TOKEN`.** Once the PR-blocking issue was
fixed, the next re-run got further — all the way to actually
attempting `cargo publish` — and failed there instead: `please
provide a non-empty token`. Fixed by creating the secret properly,
not by pasting a plaintext value into a workflow file: fetched the
repo's public key (`GET .../actions/secrets/public-key`), encrypted
the crates.io token with it using a libsodium sealed box (`PyNaCl`'s
`SealedBox`, matching exactly what GitHub's secrets API requires), and
uploaded only the encrypted value (`PUT
.../actions/secrets/CARGO_REGISTRY_TOKEN`). The plaintext token was
held only in a shell environment variable for the duration of that one
encryption step and never written to a file, logged, or echoed.

**3. crates.io's own email-verification gate.** The next re-run
authenticated successfully against crates.io with the new token, and
failed on crates.io's own side instead: *"A verified email address is
required to publish crates to crates.io."* Outside anything fixable
from the GitHub side — resolved once the account's crates.io email was
verified directly.

## Outcome, verified independently

After the third fix, `Release` ran to completion for real:
`published argenv 0.1.0` in the workflow's own log, a real git tag
(`argenv-v0.1.0`), and a standing release PR (#2) opened for the next
version. Independently confirmed afterward via crates.io's own public
API (`GET https://crates.io/api/v1/crates/argenv`) rather than trusted
from the workflow log alone — `argenv` is genuinely live at `0.1.0`.

## One small, non-blocking loose end

The successful run's log also shows: `failed to open file
.../crates/argenv/CHANGELOG.md: No such file or directory — the git
release body will be empty.` The publish itself succeeded regardless
— `release-plz` expected a `CHANGELOG.md` at the crate's own path and
none exists yet, so the GitHub Release page for `v0.1.0` has no
changelog text. Purely cosmetic, not investigated further this
session; worth fixing whenever `argenv` is next touched.

## What's still pending

With `argenv` now genuinely published, the sequencing decision from
the previous entry can proceed: start the `atpret` repo under
`sync-dot-mesh`, with `argenv` pulled in as an ordinary `cargo add`
dependency rather than a path dependency.
