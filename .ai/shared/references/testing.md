# Testing and verification reference (Layer 3)

## Current state

The repository combines **ICM coordination enforcement** with the **Sai
application foundation skeleton** (verified 2026-12-28 on `main` at `b429c7c`, PR #136 merge):

- Go product core: `cmd/sai`, `internal/`, shared `go.mod` / `go.work`.
- SwiftUI shells and `SaiKit` packages under `apps/apple/`.
- Design CI: `cmd/sai-design-check` plus `.github/workflows/sai-design-language.yml`.
- Prototype plugin lane under `prototypes/plugins/` (mechanical contract in
  `docs/architecture/SAI-PROTOTYPE-LANE-ENFORCEMENT.md`).
- Verification kernel: `cmd/sai-verify` (feature map + preservation proofs).

There is not yet a full product feature test matrix; use the checks below that
match the files you touch.

## Infrastructure checks (ICM / scripts)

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

## Application and kernel checks (Go / design / prototype)

| Files touched | Required check (local Linux OK unless noted) |
|---|---|
| `cmd/**`, `internal/**`, `go.mod`, `go.work` | `go test -race ./...`; `go vet ./...` |
| `cmd/sai-verify/**`, `.cursor/hooks/sai-verify.sh`, feature map docs | Full chain from `.github/workflows/agent-audit.yml`: `go run ./cmd/sai-verify drive --evidence <path>` → `doctor` → `preserve --base-ref origin/main` → `proof` (evidence file must be non-empty JSON after `proof`) |
| `cmd/sai-design-check/**`, `design/**`, `apps/apple/**`, `prototypes/**` | `go test ./cmd/sai-design-check/...` (includes `prototype_lane_test.go`); on **macOS CI** also `go run ./cmd/sai-design-check` and Swift builds per `sai-design-language.yml` |
| `openclaw-dashboard/**` (gateway / smoke scripts) | Steps under `Verify OpenClaw gateway loopback bind` in `agent-audit.yml` |
| `scripts/render-sai-feature-maps`, generated Pages HTML | `scripts/render-sai-feature-maps --check` (see `docs/pages-pr-sessions/README.md`) |

### `sai-verify` on Cloud Agents

Before push, bind evidence the same way CI does (default path
`.git/sai-verify-evidence.json`):

```bash
EV=.git/sai-verify-evidence.json
go run ./cmd/sai-verify drive --evidence "$EV"
go run ./cmd/sai-verify doctor --evidence "$EV"
go run ./cmd/sai-verify preserve --base-ref origin/main
go run ./cmd/sai-verify proof --evidence "$EV"
```

If project hooks are enabled (`.githooks`), the pre-commit wrapper expects
fresh evidence; stale evidence fails closed.

**Cursor project hooks** (`.cursor/hooks.json` + `sai-verify`) deny most shell
while evidence is unbound. Recovery allows only these exact commands (repo root
as cwd, no `cd`, `&&`, or redirection): `go run ./cmd/sai-verify drive` and
`go run ./cmd/sai-verify proof`. Run other shell only after `drive` binds
`.git/sai-verify-evidence.json` at the current HEAD.

## CI workflows (source of truth)

| Workflow | Triggers | Role |
|---|---|---|
| `.github/workflows/agent-audit.yml` | All pushes and PRs to `main` | ICM scripts, OpenClaw smoke self-tests, JSON/schema lint, **full `go test -race ./...`**, **`sai-verify` kernel** |
| `.github/workflows/sai-design-language.yml` | Path filter: `apps/apple`, `design`, `cmd/sai-design-check`, `cmd/sai`, `internal`, `prototypes`, etc. | macOS: design checker, Swift package / iOS simulator compile |
| `.github/workflows/feature-maps-pages.yml` | PR `build` (no `github.token` on candidate); `main` deploy | Feature-map HTML + `pr-sessions.html`; renderer runs without secrets |

## Rules

1. Record exact commands and results in
   `.ai/runs/<task-id>/04_verify/output/verification.md`.
2. Record relevant failures verbatim, plus skipped checks and environment
   limitations (for example Swift builds skipped on Linux).
3. Never describe a check as passing if it was skipped, unavailable, or only
   partially run. Write `skipped: <reason>` instead.
4. When the product stack grows (persistence, APIs, UI flows), extend this
   file with migration, integration, and security commands via a reviewed
   commit.