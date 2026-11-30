# NOW

Doing: Unified agent documentation on `chore/unify-agent-docs`: consolidated `AGENTS.md` as the single source of truth, converted `CLAUDE.md` to `@AGENTS.md`, and initialized `docs/AGENT_LOG.md`.

State:
- `main` is at `77f2ab9ca930daecd11ce7719010e80c9d9bcd0f` (PR #1 merged root `AGENTS.md`, `CLAUDE.md`, and `NOW.md`).
- Go `1.23` service (`go.mod`, `modernc.org/sqlite` v1.33.1) with `cmd/copyarr/main.go`, `internal/{api,config,db,engine,logging,privateering,rclone,rtorrent}`, `Dockerfile`, `docker-compose.example.yml`, and `unraid/copyarr.xml`.
- `AGENTS.md` is now the canonical instruction file; `CLAUDE.md` points to `@AGENTS.md`; `docs/AGENT_LOG.md` exists; no `HANDOVER.md` or nested instruction files exist in the repo.
- CI (`.github/workflows/ci.yml`) runs `go mod tidy`, `go test ./...`, `go vet ./...`, and `docker build -t copyarr:ci .`; publishes `ghcr.io/swamp2k/copyarr` on `main` and `v*` tags.
- Unresolved static finding from prior audit (re-verified in `internal/privateering/pusher.go:60,99,102,118`): `Pusher.lastPush` is accessed without synchronization by `maybePush` and `PushNow`. Race-detector reproduction and runtime impact remain unverified; no tests exist under `internal/privateering/` (engine snapshot coverage exists in `internal/engine/privateering_test.go`).
- `README.md` still lists Nexus registration, accounts/auth, and checksums as later work. Deployment health and local Go/Docker test runs remain unverified on this host (`go` and `docker` are not installed here).

Next step: Review and merge `chore/unify-agent-docs` into `main` when ready, or continue implementation work.

Blocked by: None for docs task (`go`/`docker` unavailable in this environment for local test/build verification).

Updated: 2026-11-30
