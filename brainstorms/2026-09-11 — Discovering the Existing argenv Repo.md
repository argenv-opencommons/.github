# 2026-09-11 — Discovering the Existing argenv Repo

## Starting assumption, corrected

Initial plan (made while designing `atpret`, under `sync-dot-mesh`)
was to create a brand-new `argenv` repo from a provided spec document,
under the `sync-dot-mesh` org, as a supporting crate for `atpret`'s CLI.

Corrected immediately: a real, substantially-built `argenv` already
existed, under its own separate org — `argenv-opencommons` — not
`sync-dot-mesh`. The provided spec doc didn't describe the project in
full. Given org-admin access to verify directly rather than work from
the doc alone.

## What was actually found, by cloning and reading the real repo

Far more built out than the doc suggested:
- ~3,365 lines across `src/`/`tests/` — `input.rs` (449 lines),
  `invocation.rs` (327), `lint.rs` (289), `record.rs` (288), full
  contract/versioning/date-validation modules.
- Six dedicated test files: declaration rules, linting, document
  round-tripping, schema generation, and the full scenario walkthrough
  the README describes as the spec itself.
- Dual `MIT OR Apache-2.0` licensing — already correct for a
  general-purpose crate meant for external consumption.
- Three working CI jobs already, one genuinely clever: a conformance
  job validating the emitted JSON Schema against an independent Python
  `jsonschema` engine, specifically so the schema is checked by
  something other than the code that produced it — a real, deliberate
  correctness discipline worth preserving as-is.
- A `dev/flake.nix` deliberately kept outside the repo root, with its
  own comment explaining why: `argenv` is published to crates.io, not
  as a Nix module, and a root-level `flake.nix` would invite the two
  to be confused. A smart distinction that doesn't apply to
  `sync-mesh-core` or `atpret` (neither is meant to be consumed as a
  Rust library the way `argenv` is) — not something to "fix" to match
  those projects' conventions.
- More sophisticated dev tooling in a couple of real respects worth
  learning from elsewhere, not correcting here: `nix-vscode-extensions`
  (pulling editor extensions from Open VSX directly, cleaner than a
  manual hash-then-paste workflow) and `cargo-llvm-cov` wired to
  Coverage Gutters for real inline coverage.

## Real gaps identified, confirmed by reading the live repo and history

- No conventional-commit enforcement — real history mixed `fix:`/
  `refactor:` with plain `init`, `Initial commit`, `major: reshape`.
- No branch protection at all (API returned 404 "Branch not
  protected"). All three merge methods still enabled.
- No changelog automation — `CHANGELOG.md` existed but nothing in CI
  generated or maintained it.
- No backlog/brainstorm docs convention (this repo did not yet exist).

## Sequencing decision

`argenv` gets fully polished — CI hardening, automated releases,
published to crates.io — *before* `atpret` starts depending on it, so
`atpret` can pull it in as an ordinary `cargo add argenv` dependency
rather than a path dependency to a sibling repo. Real usage inside
`atpret` afterward is expected to surface design friction a pure
unit-test suite wouldn't catch — "developed in parallel to be battle
tested," in the words of the instruction that set this sequencing.
