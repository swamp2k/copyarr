# Agent Log

## 2026-11-30
- **Agent used**: Gemini 4 Hydrogen (High)
- **Summary of changes**:
  - Audited `AGENTS.md`, `CLAUDE.md`, and `NOW.md` against `.github/workflows/ci.yml`, `go.mod`, `Dockerfile`, `README.md`, `cmd/copyarr/main.go`, and `internal/`.
  - Consolidated repository instructions into `AGENTS.md` as the single source of truth, preserving verified transfer-safety invariants, `NOW.md` session bookmark rules, and `.github/workflows/ci.yml` checks (`Go 1.23`, `go mod tidy`, `go test ./...`, `go vet ./...`, `docker build -t copyarr:ci .`).
  - Replaced `CLAUDE.md` with `@AGENTS.md` pointer only; dropped the obsolete dual-sync rule and references to non-existent `HANDOVER.md`/nested instruction files.
  - Created `docs/AGENT_LOG.md` and refreshed `NOW.md` to clear stale PR #1 merge notes (PR #1 landed on `main` at `77f2ab9`).
- **Gotchas/Decisions**:
  - `go` and `docker` are not installed on this host, so Go tests, `go vet`, and Docker builds were not executed here (docs-only change).
  - Pre-existing static finding remains unverified at runtime: `Pusher.lastPush` in `internal/privateering/pusher.go` (`60,99,102,118`) is read/written without synchronization across the background ticker (`maybePush`) and `PushNow`, and `internal/privateering/` still has no unit tests.
- **Next steps**:
  - Review and merge `chore/unify-agent-docs` into `main` when ready.

## 2026-11-30 — Supervisor review corrections
- **Agent used:** Claude Opus 5.5 (Supervisor)
- **Summary of changes:**
  - Reverted `NOW.md` to the `main` version so the project bookmark is preserved (supersedes the `NOW.md` update noted above).
  - Restored the conditional `HANDOVER.md` and nested-instruction rules (supersedes the drop noted above).
- **Gotchas/Decisions:** Applied after owner review; documentation only.
- **Next steps:** Review and merge `chore/unify-agent-docs`.
