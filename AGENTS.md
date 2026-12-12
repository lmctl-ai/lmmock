# AGENTS.md for lmmock

lmmock is a Go HTTP/protocol mock host driven by compiled lmcode programs. Project knowledge lives in `durable-memory/`. Start at `durable-memory/index.md`, then open only the relevant chapters; `durable-memory/ci-status.md` covers build, test, CI pins and status. Markdown only, one h1 per note, no emoji, no secrets.

Rules: never commit secrets, never force-push, run the relevant `tests/` script locally before pushing workflow or test changes.

## Relationships

```repo-map
repo: lmctl-ai/lmmock
depends_on: lmctl-ai/lmcode-go, lmctl-ai/lmctl
tests: lmctl-ai/miniplayer   # openai-http workflow
dependents: lmctl-ai/lmconn, lmctl-ai/n8n, lmctlhq/lmctl-mono
```
