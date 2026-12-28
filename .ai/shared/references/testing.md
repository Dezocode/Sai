# Testing and verification reference (Layer 3)

## Current state

The repository ships ICM coordination infrastructure **plus** a Go verification
kernel (`cmd/sai-verify`, `cmd/sai-design-check`), native Apple packages under
`apps/apple/`, a non-shipping prototype lane under `prototypes/plugins/`, and
OpenClaw dashboard scaffolding under `openclaw-dashboard/`. GitHub Actions is the
authoritative test matrix (verified 2026-12-28 at `b429c7cc`; no `main`
commits since 2026-12-07).

**Go toolchain:** CI installs Go **1.22** (`.github/workflows/agent-audit.yml`,
`sai-design-language.yml`, `anti-regression.yml`, `feature-maps-pages.yml`).
Root `go.mod` may declare a lower `go` directive; use 1.22+ when running tests
locally.

Application architecture and product scope are documented in `README.md` and
`docs/architecture/SAI-APP-FOUNDATION.md`.

## Path-based relevance

Before a change, list feature-map obligations for touched files:

```bash
go run ./cmd/sai-verify relevant --path <file> --tool <ToolName>
```

The canonical map lives under `.cursor/skills/verify-sai/features/`.

## Infrastructure checks (ICM — agent-audit)

These run on every push and on pull requests targeting `main`
(`.github/workflows/agent-audit.yml`).

| Files touched | Required check |
|---|---|
| `scripts/*`, `.githooks/*` | `bash -n <file>` syntax check; executable bit set |
| `*.json` | parse with `python3 -m json.tool` or `jq .` |
| `*.yaml`, `*.yml` | parse with `python3 -c 'import yaml,sys;yaml.safe_load(open(sys.argv[1]))'` (or equivalent) |
| Event/manifest payloads | validate against `.ai/shared/schemas/*.schema.json` |
| Audit metadata | `scripts/verify-agent-audit <range>` |
| `.ai/**` structure | `scripts/verify-semantic-hierarchy` |
| Agent profiles, Claude SDK scaffold, contracts | `scripts/verify-agent-setup` |
| Scaffold / contract-review regressions | `scripts/verify-scaffold-safety` |
| Contract shell allowlists | `scripts/verify-contract-shell-allowlist` |
| Merge HANDOFF gate | `scripts/verify-merge-handoff <range>` |
| OpenClaw gateway bind / deps / health / telegram smoke negatives | `openclaw-dashboard/scripts/verify-gateway-bind.sh` and related self-tests (see workflow) |

## Go verification (agent-audit)

When Go sources or the verify-sai map change, run the same kernel checks CI uses:

```bash
unset GITHUB_TOKEN GH_TOKEN   # match CI untrusted checkout semantics for proof/drive
go test -race ./...
go vet ./...
EV="${TMPDIR:-/tmp}/sai-verify-evidence.json"
go run ./cmd/sai-verify drive --evidence "$EV"
go run ./cmd/sai-verify doctor --evidence "$EV"
go run ./cmd/sai-verify preserve --base-ref origin/main
go run ./cmd/sai-verify proof --evidence "$EV"
```

`preserve` requires a fetched `origin/main` with a trusted-base `cmd/sai-verify`
when testing preservation policy locally.

Feature-map detail: `.cursor/skills/verify-sai/features/protected-ci.md`.

## Apple / Sai Design Language

Workflow `.github/workflows/sai-design-language.yml` runs on changes under
`apps/apple/**`, `design/**`, `cmd/sai/**`, `cmd/sai-design-check/**`,
`internal/**`, `prototypes/**`, `go.mod`, or the workflow file. On macOS runners:

```bash
go test ./cmd/sai-design-check/...
go run ./cmd/sai-design-check
swift build --package-path apps/apple/Packages/SaiKit
swift build --package-path apps/apple
```

Prototype SwiftUI/design inside `prototypes/plugins/<plugin>/` may explore freely;
structural lane isolation and production design authority are still enforced.
Contract: `docs/architecture/SAI-PROTOTYPE-LANE-ENFORCEMENT.md`.

## Other protected workflows

| Workflow | Trigger | Key check |
|---|---|---|
| `anti-regression.yml` | PR to `main` (`pull_request_target`) | trusted-base `python3 .github/policy/anti-regression.py` |
| `pr-line-budget.yml` | PR to `main` | GitHub `additions` ≤ 1200 |
| `feature-maps-pages.yml` | map/renderer paths | `scripts/render-sai-feature-maps --check` |

## Rules

1. Record exact commands and results in
   `.ai/runs/<task-id>/04_verify/output/verification.md`.
2. Record relevant failures verbatim, plus skipped checks and environment
   limitations.
3. Never describe a check as passing if it was skipped, unavailable, or only
   partially run. Write `skipped: <reason>` instead.
4. When adding a new stack or workflow, extend this file via a reviewed commit;
   keep `.cursor/skills/verify-sai/features/` maps in sync (`/maintain-verification-skill`).