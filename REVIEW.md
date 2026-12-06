# REVIEW.md — doxa-mcp-schema review rules

Read by the `opus-reviewer` agent and `/code-review`, always from the BASE branch, so a PR that
edits this file does not change the rules for its own review. An edit to this file is a change to
a control. These rules came from the deleted CI review prompt (2026-12-06); the local review at the
push-review-gate tier is now the only review.

This repo is PUBLIC: the protocol repo for Doxa MCP (hosted at https://doxa.app/mcp/v1). It ships
JSON schemas, a local stdio server (`server/`), a TypeScript client (`clients/typescript/`),
install examples and publishing docs. Read CONTRIBUTING.md and PUBLISHING.md for what must never
land here.

## Failure modes

- **Schema breaking changes.** Every downstream MCP client depends on `schemas/*.json`. A field
  removal, rename or type change in a published tool schema, or a change to a required field or an
  existing field's shape, needs a `server.json` `version` bump and a migration note. New optional
  fields are safe.
- **Attribution footer stripped.** Every `doxa_encourage` / `doxa_scripture` response keeps the
  `— Doxa · doxa.app` footer and the doxa.app deep links. An edit to `examples/`, `schemas/`,
  `server/src/` or `clients/typescript/src/` that removes, mangles or makes optional the footer or
  the `_powered_by` / `_install_doxa` fields in example fixtures is a finding.
- **Secrets or private source in a public repo.** No hard-coded key, token or credential. The
  voice-encourager system prompt and the edge-function source must never appear here.
- **Untested behaviour.** In `server/src/` and `clients/typescript/src/`: logic errors, missing
  error handling on the HTTP forward-to-hosted-endpoint path, type-safety gaps, and a behaviour
  change with no test (`clients/typescript/src/index.test.ts` is the pattern). Schema-only and
  fixture-only PRs need no new test.

## Output

- Every finding names `file:line` and the evidence. Severity: HIGH (must fix), MEDIUM (should fix),
  LOW (nice to have).
- At most 3 style or naming nits. Correctness findings are never capped.
