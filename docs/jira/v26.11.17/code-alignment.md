# code-alignment — deepwiki-rs v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/deepwiki-rs`
- Branch at generation: main
- HEAD: d70d1e873ef4ef52de05a84a48b3b54c14866d25
- Tracked files: 213
- Tracked docs markdown: 53

## Build manifests (tracked at the commit above)
- `Cargo.toml`
- `README.md`

## Top-level layout (tracked file counts)
- `.`: 8
- `.agents`: 4
- `.claude`: 4
- `.github`: 2
- `.terrain`: 25
- `assets`: 20
- `docs`: 53
- `skills`: 5
- `src`: 92

## Prior doc waves
- `docs/jira/v26.9.19`
- `docs/jira/v26.11.16`

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/deepwiki-rs
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`
