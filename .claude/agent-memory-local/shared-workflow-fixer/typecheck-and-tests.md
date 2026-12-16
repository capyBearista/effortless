---
name: typecheck-and-tests
description: How to run effortless's tests and typecheck; the typecheck needs types that only an interactive plugin-dir session generates.
metadata:
  type: reference
---

- Tests: `bash tools/test.sh` (runs `claude plugin test .`). Last full run: 244 pass, 0 fail.
- Typecheck: `tsconfig.json` extends `.claude-plugin/types/tsconfig.json` (gitignored). Claude Code writes that folder only when an interactive `claude --plugin-dir .` session loads the repo; `claude -p` and `claude plugin test .` do not. After that, `npx -p typescript tsc -p .` runs.
- On 2026-12-16 (`b8dea1a`) it reported 177 errors that already existed (64 in hooks/, 113 in tests/). Compare counts before and after a change; do not read the total as a regression.

**Why:** the missing generated folder made `tsc -p .` look broken; the old scratch-tsconfig workaround is no longer needed.
**How to apply:** if `.claude-plugin/types/` is missing, ask for (or run in tmux) one interactive plugin-dir session, then run tsc.
