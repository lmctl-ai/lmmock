# CI pins, build and status

Build: `go build -o build/lmmock ./cmd/lmmock`. Full suite: `lmscript test.lms` (needs `npm ci --prefix tests/vercel` and `tests/mcp`). Workflows live in `.github/workflows/`.

Two published npm `@lmctl-ai/lmctl` installs are used on purpose. The old adapter (0.2.448, `LMMOCK_LMCTL_PACKAGE`) still has `lm_agent` and the external miniplayer provider and ACP profiles; published-client tests must run its `bin/lmscript`. The newer compiler (0.2.482, `LMSCRIPT_BIN`) compiles lmcode but retired `lm_agent`, so never run adapter-driven scripts with it.

Status: the 2026-11 failures of the published-client, ACP profile and release workflows came from running adapter scripts with the newer compiler. Tests now pick the adapter from `LMMOCK_LMCTL_PACKAGE`.
