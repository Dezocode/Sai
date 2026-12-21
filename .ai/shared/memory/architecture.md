# SAI — Durable architecture memory

> Only verified, durable knowledge belongs here. Label uncertainty. Never
> record guesses. Update via reviewed commits only.

## Product

SAI is an app for parents to give their children access to the internet and
AI tools safely, supporting parental-guided growth with technology
(per `README.md`, verified 2026-07-14).

## Codebase state (verified 2026-12-28, `main` at `b429c7c`, PR #136 merge)

Sai **application foundation skeleton** coexists with ICM infrastructure:
Go (`cmd/sai`, `internal/`), SwiftUI (`apps/apple/`), OpenAPI (`api/`),
design CI (`cmd/sai-design-check`), prototype lane (`prototypes/plugins/`),
and verification kernel (`cmd/sai-verify`). Lane enforcement and prototype
design freedom are on `main`; next product successor is
`prototype/sai-author-shell` under `prototypes/plugins/author/` (see
`docs/architecture/SAI-PROTOTYPE-PLUGIN-LANE.md`). Product domains and
persistence are still minimal; authoritative contracts are
`docs/architecture/SAI-APP-FOUNDATION.md` and `README.md`.

## Agent system architecture

- ICM (arXiv:2603.16021) filesystem workspace under `.ai/` — see
  `.ai/CONTEXT.md` for the layer map.
- Cursor Marketplace plugins are enabled at project scope in
  `.cursor/settings.json` and indexed under `.ai/plugins/` (decision 0004).
  First plugin: pstack (`/poteto-mode`). Cloud Agents pin the project
  Custom Mode `/lauren-mode` with alias `/lauren` (decisions 0005, 0006).
- `.cursor/skills/verify-sai/` is the canonical feature map; `cmd/sai-verify` is the only machine parser.
- Three agents: CEO (orchestrator), secretary-dezocode, secretary-monaecode.
  Charters under `.ai/agents/_roles/`; named agent profiles under
  `.ai/agents/<name>/`.
- Reporting to Slack #agentupdates via `scripts/agent-report`, wired through
  `.githooks/` (installed with `scripts/install-agent-hooks`).
- Google Drive is a replicated recovery layer per `.ai/_config/sync-policy.md`.
