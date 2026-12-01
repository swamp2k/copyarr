# Repository Instructions

`AGENTS.md` is the single source of truth for agent guidance in this repository. `CLAUDE.md` imports `@AGENTS.md`.

## Session Workflow

- Read `README.md`, `NOW.md`, and `docs/AGENT_LOG.md` at the start of every session before making changes. Also read `HANDOVER.md` when present and follow applicable nested instructions; leave nested instruction files unchanged.
- Keep `NOW.md` current and update it before ending a session using `Doing`, `State`, `Next step`, `Blocked by`, and `Updated (YYYY-MM-DD)`. Preserve relevant findings, base entries on verified facts, and explicitly mark uncertainty.
- Before finishing a task or handing off work, append a concise entry to `docs/AGENT_LOG.md` (Date, Agent used, Summary of changes, Gotchas/Decisions, Next steps).

## Codebase Overview

- **Stack**: Go `1.23` (`go.mod`, `modernc.org/sqlite`), embedded web UI, `rclone`, Docker, and Unraid template.
- **Entry point**: `cmd/copyarr/main.go` (defaults to `-config /config/config.json`, SQLite DB at `<data_dir>/copyarr.db`, HTTP listen address `:8686`).
- **Packages (`internal/`)**:
  - `config` — JSON config loading (`config.example.json`) and writable `rclone.conf` setup.
  - `db` — SQLite schema/queries and log retention cleanup (`maintenance.go`).
  - `engine` — Serial transfer queue, staging, verification, retries, filtering, and retention cleanup.
  - `rclone` — `rclone` CLI wrapper.
  - `rtorrent` — Optional XML-RPC readiness client.
  - `privateering` — Optional Nexus snapshot pusher and SQLite-backed settings.
  - `logging` — Database-backed application logging.
  - `api` — HTTP API (`server.go`, `extensions.go`) and embedded dashboard (`ui.go`, `ui_extensions.go`).
- **Deployment**: `Dockerfile` (`golang:1.23-alpine` + `rclone/rclone:1.75.1` on `alpine:3.20`), `docker-compose.example.yml`, and `unraid/copyarr.xml`.

## Transfer Safety Invariants

- Preserve transfer safety: copy to `.copyarr-staging/<job-id>`, verify, and commit before deleting move sources.
- Retention cleanup (`cleanupRule` in `internal/engine/engine.go`) must remain limited to recorded managed destinations whose current size matches the recorded size.

## Checks & CI

For code changes, run the checks defined in `.github/workflows/ci.yml`:

- `go mod tidy`
- `go test ./...`
- `go vet ./...`
- `docker build -t copyarr:ci .`

Report any checks that could not run in the current environment. CI publishes `ghcr.io/swamp2k/copyarr` only after tests pass on `main` or `v*` tags.
