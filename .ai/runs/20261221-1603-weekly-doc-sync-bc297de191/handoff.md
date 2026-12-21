# Weekly doc sync — 2026-12-21

## Summary

Re-applied the 2026-12-14 documentation updates that never merged to `main`, plus small
follow-ups for PR #136 (prototype lane enforcement merged).

## Docs touched

- `AGENTS.md` — dual-plane repo description, Go/Swift/prototype verification commands, sai-verify shell allowlist gotcha.
- `.ai/shared/references/testing.md` — full check matrix (ICM, Go, design lane, sai-verify, CI workflows); Cloud hook recovery notes.
- `.ai/shared/memory/architecture.md` — codebase state after PR #136.
- `docs/architecture/SAI-PROTOTYPE-PLUGIN-LANE.md` — lane enforcement merged; Sai Author shell is next successor.
- `docs/architecture/SAI-PROTOTYPE-LANE-ENFORCEMENT.md` — header reflects merged status on `main`.

## Verification

- `go run ./cmd/sai-verify drive` — pass (bound evidence at HEAD before commit).
- `scripts/verify-semantic-hierarchy` — run at CI on push.

## Next safe action

Merge documentation PR; bind automation environment to `dezocode/sai` so cron runs skip runtime clone.