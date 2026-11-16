# deepwiki-rs migration plan v26.11.16

Standing: UNVERIFIED

## Identity
- path: /Users/sac/deepwiki-rs
- remote: https://github.com/seanchatmangpt/deepwiki-rs (fork of sopaco/deepwiki-rs)
- branch@sha: main@27dbd3e, last commit 2026-09-14, 341 commits, 8 MB
- languages/build: Rust (Cargo.toml, Cargo.lock), litho.toml
- nested repos: none

## Observed state
- dirty=1 `M`: src/generator/preprocess/mod.rs
- untracked=3: docs/jira/ (v26.9.19 catalogue)
- ahead 0 / behind 5 origin/main; stash 0
- unpushed branch: feat/semantic-documentation-26-9-14 @9c639e6 (no upstream; 0 commits
  beyond origin/main by rev-list, so its content may already be merged -- verify)
- build dirs: no target/
- submodules: none

## What it is
Litho (deepwiki-rs): Rust AI-driven repo-wiki generator (DeepWiki-like). Sean's fork adds a
semantic-documentation feature branch with receipts/IRI guards.

## Classification
WARM (census agrees).

## Migration risk
LOW-MEDIUM. One modified source file and one local-only branch. Upstream fork holds the rest.

## Recommended action
COMMIT-PUSH
1. `git diff src/generator/preprocess/mod.rs` -- DECISION: keep or discard.
2. `git add -A && git commit -m "wip: preprocess change + v26.11.16 catalogue"`
3. `git push origin main`
4. `git push -u origin feat/semantic-documentation-26-9-14`
5. No build dir to remove. Re-clone on new machine.

## First commands on the new machine
`cargo check && cargo test`

## See Also
- ../v26.9.19/
- /Users/sac/docs/jira/v26.11.16/README.md
