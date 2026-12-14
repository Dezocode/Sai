# Handoff — docs sync testing.md + AGENTS.md

Weekly documentation automation (2026-12-14). No product commits since 2026-12-07;
addressed chronic drift: Layer-3 testing reference and Cloud AGENTS.md still claimed
"no application code" while CI runs `go test -race`, `sai-verify` proof chain, Sai
Design Language on macOS, and prototype lane checks.

## Changes

- `.ai/shared/references/testing.md` — document Go 1.22 CI matrix, sai-verify
  commands, design-language workflow, anti-regression/line-budget/pages workflows,
  path-based `relevant` helper.
- `AGENTS.md` — "What this repo is" and "Running the checks" aligned with README,
  SAI-APP-FOUNDATION, and `protected-ci.md`.

## Verification

- `go test -race ./...` — pass (linux, go1.22.2)
- `scripts/verify-semantic-hierarchy` — pass

## Risks

- `.ai/shared/memory/architecture.md` still dated 2026-07-14 ("no application code");
  left unchanged this PR to keep scope docs-only and avoid memory-layer churn without
  a separate reviewed decision.