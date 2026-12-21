# Weekly doc sync 2026-12-28

Rebased the unpublished `docs/weekly-doc-sync-20261221` content onto `main`
at `b429c7c` (PR #136 merged). Updated developer-facing guides that still
claimed the repo had no application code.

## Docs touched

- `AGENTS.md` — two-plane repo model (Sai foundation + ICM), Go 1.22 toolchain,
  `sai-verify` shell allowlist recovery.
- `.ai/shared/references/testing.md` — Go/design/prototype/Pages checks aligned
  with `agent-audit.yml` and `feature-maps-pages.yml`.
- `.ai/shared/memory/architecture.md` — foundation skeleton state, lane
  enforcement merged, `prototype/sai-author-shell` successor named.

## Verification

- `scripts/verify-semantic-hierarchy` (pre-push on branch)
- `go run ./cmd/sai-verify drive` before commit on Cloud VM

## Next safe action

Open PR `docs/weekly-doc-sync-20261228` → `main`; CI should run doc-only ICM
audit. If GitHub integration cannot create PRs, use compare link from push output.