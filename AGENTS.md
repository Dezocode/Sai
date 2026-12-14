# AGENTS.md

Repo-wide agent guidance. For the full coordination protocol read
`.ai/CONTEXT.md` first, then `.cursor/rules/sai-coordination.mdc` (Cursor) or
`CLAUDE.md` / `CODEX.md` (other runtimes). This file only adds the
environment/runtime notes that are not obvious from those documents.

## Cursor Cloud specific instructions

### What this repo is
SAI is a native Apple client plus Go core (see `README.md` and
`docs/architecture/SAI-APP-FOUNDATION.md`). This repository still centers on ICM
agent coordination (`.ai/`, `scripts/*`, `.githooks/*`), but also ships:

- **Verification kernel** — `cmd/sai-verify` (feature-map parser/doctor) and
  `cmd/sai-design-check` (Sai Design Language + prototype lane gates).
- **Apple surfaces** — `apps/apple/`, `design/`, enforced by
  `.github/workflows/sai-design-language.yml` on macOS CI.
- **Prototype lane** — non-shipping plugins under `prototypes/plugins/` per
  `docs/architecture/SAI-PROTOTYPE-LANE-ENFORCEMENT.md`.
- **OpenClaw dashboard** — operational/docs scaffold under `openclaw-dashboard/`.

Protected CI on every push/PR: `.github/workflows/agent-audit.yml` (ICM +
`go test -race ./...` + `sai-verify` proof chain). Additional workflows:
`anti-regression.yml`, `pr-line-budget.yml`, `sai-design-language.yml`,
`feature-maps-pages.yml`.

### Toolchain (Cloud Agent base image)
Preinstalled for ICM checks: `bash`, `git`, `python3`, PyYAML, `jq`, `gh`.
**Go 1.22** is required for kernel tests (CI installs it via `actions/setup-go`;
use the same locally). Swift/Xcode matter only when you touch Apple packages —
those compile on macOS runners in `sai-design-language.yml`, not on every Linux
Cloud Agent VM.

`rclone` is optional; without it, `scripts/agent-sync-drive` records Drive sync
as pending and exits 0. The startup update script re-asserts executable bits on
`scripts/*` and `.githooks/*`.

### Running the checks
Authoritative matrix: `.ai/shared/references/testing.md` and
`.cursor/skills/verify-sai/features/protected-ci.md`. On a typical docs/script
change, run at least:

- `scripts/verify-semantic-hierarchy`
- `scripts/verify-agent-audit <range>` (e.g. `-n 20 HEAD`)
- `scripts/verify-merge-handoff origin/main..HEAD`

When Go or verify-sai map files change, also run `go test -race ./...`,
`go vet ./...`, and `go run ./cmd/sai-verify doctor` / `proof` (see testing.md).
When Apple/design/prototype paths change, expect the Sai Design Language workflow
on PRs.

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
