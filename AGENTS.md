# AGENTS.md

Repo-wide agent guidance. For the full coordination protocol read
`.ai/CONTEXT.md` first, then `.cursor/rules/sai-coordination.mdc` (Cursor) or
`CLAUDE.md` / `CODEX.md` (other runtimes). This file only adds the
environment/runtime notes that are not obvious from those documents.

## Cursor Cloud specific instructions

### What this repo is
Two cooperating planes share one repository:

1. **Sai product foundation** — the native parent/child safety app skeleton:
   Go core (`cmd/sai`, `internal/`), SwiftUI clients (`apps/apple/`),
   `api/openapi.yaml`, design-language CI, and the non-shipping prototype
   plugin lane (`prototypes/plugins/`). Start with `README.md` and
   `docs/architecture/SAI-APP-FOUNDATION.md`. Prototype lane authority is in
   `docs/architecture/SAI-PROTOTYPE-LANE-ENFORCEMENT.md`.
2. **ICM agent coordination** — `.ai/` contracts plus Bash verifiers
   (`scripts/*`), optional git hooks (`.githooks/*`), and
   `.github/workflows/agent-audit.yml`.

`cmd/sai-verify` is **repository verification infrastructure** (feature map +
preservation kernel). It is not the product backend.

### Toolchain (already present on the base image; no install step)
`bash`, `git`, `python3` (stdlib for checks), `PyYAML` (YAML validation),
`jq`, `gh`, and **Go 1.22** (for `go test`, `go vet`, and `sai-verify`) are
preinstalled on Linux Cloud Agents. **Swift / Xcode** builds run on macOS
GitHub Actions (`.github/workflows/sai-design-language.yml`), not on the
Linux Cloud VM image. `rclone` is **not** installed and is optional —
`scripts/agent-sync-drive` records Drive sync as "pending" and exits 0 when it
or `SAI_DRIVE_REMOTE` is missing.

### Running the checks (this is the "test/lint/build" for this repo)
Run the same suite CI runs — sources: `.github/workflows/agent-audit.yml`,
`.github/workflows/sai-design-language.yml` (path-filtered), and
`.ai/shared/references/testing.md`. Key commands:
- `go test -race ./...` and `go vet ./...` — Go modules (Linux and macOS CI).
- `go test ./cmd/sai-design-check/...` — design contract + prototype lane gates.
- `go run ./cmd/sai-verify drive` → `doctor` → `preserve` → `proof` — trusted
  kernel (see the `Verify sai-verify kernel` step in `agent-audit.yml`).
- `scripts/verify-semantic-hierarchy` — validate `.ai/` structure + registry.
- `scripts/verify-agent-audit <range>` — commit-trailer audit (e.g. `-n 20 HEAD`).
- `scripts/verify-merge-handoff origin/main..HEAD` — HANDOFF documentation gate.
- `python3 -m json.tool <file>` / `python3 -c 'import yaml,...'` — JSON/YAML lint.

### Cursor plugins and Custom Modes

This repo enables the **pstack** marketplace plugin at project scope in
`.cursor/settings.json`. After a **new** Cloud Agent or a local window
reload on a commit that includes that file, type `/` and use `/poteto-mode`
or `/setup-pstack`. ICM index: `.ai/plugins/pstack/`. Cursor does not load
plugins from `.ai/`.

The project Custom Mode for Cloud Agents is `/lauren-mode`
(`.cursor/skills/lauren-mode/`) with mobile alias `/lauren`
(`.cursor/skills/lauren/`). Type the hyphenated command or `/lauren`.
`/lauren mode` with a space is `/lauren` plus the word `mode`. Pin with
Option+Enter (Mac) or Alt+Enter (Windows), or choose Use as Mode, so the
skill stays on for the session. Mobile has no Option+Enter. It wraps
pstack and adds the 2026-08-19 harness (`/goal`, subscriptions,
VM-isolated subagents, steering), Browser pane notes, and `@cursor/sdk`
cloud launch notes. Do not copy the pstack tree into `.cursor/skills/`.

If `.cursor/skills/lauren-mode/` is missing, fetch `origin/main` (PR 70
merged as `8a30202`) before claiming the skill was never added. Fresh
agents on the personal env can reuse snapshot
`bld-20260819-500928d1-8214-4bc0-9bb9-e36884ef51f0`, which predates that
merge. Start a new agent on latest `main`, or check out that SHA in the
VM.

Shared pstack role models live in `.cursor/rules/pstack-models.mdc` so Cloud
Agents get them. `~/.cursor/rules/pstack-models.mdc` from `/setup-pstack`
does not apply here.

### 2026-08-19 Cloud Agent harness

- **Custom Mode.** `/lauren-mode` or `/lauren` pinned as above.
- **`/goal`.** Use `CreateGoal` / `UpdateGoal` for an objective that must
  hold until complete. Pair with the mode. Use `/loop` only for recurring
  check-ins.
- **Subagents on their own VMs.** `Task` with `environment: "cloud"` (or
  Desktop `/in-cloud`). One agent per working tree still holds.
- **Subscriptions.** Describe the wait, or `/subscribe`. Cloud agents
  auto-subscribe to PRs they create (GitHub Actions CI follow-ups).
- **Steering.** Follow-ups wait for the next tool call. They do not interrupt
  the current tool.
- **Browser pane.** `@Browser` attaches the IDE Browser. GUI proof on this
  VM uses `computerUse`. Chrome is `/usr/bin/google-chrome`.
- **Environment.** Personal dashboard env
  [6f2ece39-800a-11f1-ba66-0e7d0216e441](https://cursor.com/dashboard/cloud-agents/environments/e/6f2ece39-800a-11f1-ba66-0e7d0216e441).
  Do not commit `.cursor/environment.json` unless a co-founder wants to
  replace that personal config.

Details: `.cursor/skills/lauren-mode/references/`.

### Non-obvious gotchas
- **Commit trailers are enforced.** The cloud git identity
  (`cursoragent@cursor.com`) matches the "agent commit" detector, so **every**
  commit you make MUST include `Task-ID: YYYYMMDD-HHMM-<purpose>-<agent-id>`
  and `Agent: <name>` trailers, or `verify-agent-audit` fails in CI.
- **Merge-handoff gate.** Each agent commit's `Task-ID` must have a matching
  `.ai/runs/<task-id>/` containing `handoff.md` (>20 bytes) **or** a `HANDOFF`
  event in `events.jsonl`, or `verify-merge-handoff` fails. Create the run
  directory (with `metadata.json`) alongside the change it documents.
- **Do not casually run `scripts/agent-init` or `scripts/install-agent-hooks`.**
  They set `core.hooksPath=.githooks`, which makes commit/push auto-invoke
  `scripts/agent-report` (event queuing). The scripts themselves warn against
  this in a managed VM; leave hooks uninstalled unless intentionally testing them.
- **Slack reporting degrades gracefully.** Without `SAI_SLACK_BOT_TOKEN`,
  `scripts/agent-report` queues schema-valid events under
  `.git/agent-events/queue/` and still exits 0 — nothing is sent.
- **`sai-verify` hook shell allowlist.** While maintenance evidence is missing,
  `beforeShellExecution` denies every command except the literals
  `go run ./cmd/sai-verify drive` and `go run ./cmd/sai-verify proof` (repo root
  cwd; no chaining). Bind evidence before other shell work. See
  `.ai/shared/references/testing.md`.
