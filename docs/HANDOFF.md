# HANDOFF — effortless (capyBearista fork): native compaction by default, alert toggles (merged, fork.14)

## Objective

- **Original request:** in `capyBearista/effortless`, make Claude Code native compaction the default (keep Haiku compaction as an option, labelled "Claude Code native" vs "Haiku"); make the judge-down alert hideable but shown by default; switch the swamp, hot and cold alerts off by default; keep `idleCompaction` off; record upstream as merged so the fork does not show "behind"; update cache-tax; document `gh repo set-default`.
- **Next-session goal:** None pending — completed state snapshot. Candidates for later are under "Remaining work".

## Current state

- **Status:** completed and released.
- **Repo / branch / PR:** `main` at `b8dea1a` (Release 1.71.0-fork.14), same as `origin/main`. PR #13 merged as `23a3961`. Upstream recorded as merged with `git merge -s ours upstream/main` (`09ec1b1`, no upstream changes taken). The remote branch `feat/native-compaction-default-and-alert-toggles` is kept; the local one is deleted.
- **Working tree / artifacts:** clean apart from this file (wrap-up does not commit it).
- **Installed (checked after restart, from `installed_plugins.json`):** `effortless@capybearista` 1.71.0-fork.14, `cache-tax@claude-code-mods` 2.5.1. User settings: `compactWith` line removed (so native), `hide` = `reason,timer,swamp,hot,cold` (judge-down shown), `idleCompaction: false`.
- **Verification:** `bash tools/test.sh` 244 pass, 0 fail (on `b8dea1a`). `claude plugin validate .` passes with warnings (one fewer than before). Scratch typecheck: 42 errors that already existed, none new. Mutation checks: removing `down` from `HIDEABLE`, the hot render gate, or the cold gate each fails a test. Two independent review rounds; last verdict "ready to merge".
- **Not verified:** any behaviour in the running app (native `/compact`, the settings panel row, alert toggles, bands at 80 columns); whether a cache-tax keepwarm ping moves Claude Code's idle-compaction timer.

## Decisions and constraints

- **Compaction:** `compactWith` is `native` (default) or `haiku`. Haiku compaction is kept on purpose as a fallback option.
- **Alerts:** `hide` default is `reason,swamp,hot,cold`; `down` is hideable but shown by default. Keep `idleCompaction` off unless it can be delayed after each cache-tax ping.
- **Haiku id stays pinned:** `HAIKU_MODEL = 'claude-haiku-5-5'` in `hooks/config.ts`. Older Claude Code builds map the plain `haiku` alias to a much pricier Haiku. The user chose to keep the pin. Do not switch it to the alias.
- **Versions removed from:** the judge prompt (`MODEL_LEVELS` in `hooks/judge.ts`), UI text, `plugin.json`, `types/index.d.ts` and most of the README. A test fails if a digit-dot-digit appears in the judge instructions.
  - Kept on purpose: the benchmark table and "## Models" quote in the README, `bench/`, and session-model ids such as `claude-opus-5-5` in test fixtures.
  - The edited prompt was not re-scored on decisionbench (its holdout is spent). A comment in `judge.ts` says so.
- **Split is pure moves only** (user's choice). Two engine rules force it:
  1. `$` is followed past an import only into function declarations (`function f($)`), not arrow constants. An arrow that receives `$` makes the whole module fail to load.
  2. Every `read($, X)` / `update($, X, …)` must name an `atom(...)` declared in the same file. Atoms, and any code that reads or updates one, stay in `register.tsx`. The first attempt at a `state.ts` module broke plugin loading for this reason.
  - Both rules are in `.claude/agent-memory-local/shared-workflow-fixer/test-harness-facts.md`.
  - Two setters exist (`setConfig`, `setLoadedSession`), added in the first two moves. This breaks the later "no setters" rule on purpose; it is harmless because ES bindings are live.
- **Progress bar and sounds removed.** The code was never wired in. Hide keys `progress` and `sounds` are gone; `readConfig` drops them from old saved settings.
- **`.claude/` is tracked** except `settings.local.json`. `docs/HANDOFF.md` is tracked.
- **Earlier decisions that still hold:**
  - cache safety follows the model family, not the version (`cacheSafe` in `config.ts`);
  - no migration code for old stats;
  - stacked PRs only for big changes (this work is one PR by request);
  - never push to upstream `HeyCubit/effortless`.

## Work completed

- `c6cb5ab` feat: `compactWith` is `native` | `haiku` (default `native`; anything but `haiku` means native); settings row "Compact with: Claude Code native / Haiku"; `down` added to `HIDEABLE` in `hooks/config.ts`; `HIDDEN_BY_DEFAULT` = `reason,swamp,hot,cold`; "Judge down alert" checkbox; `/effortless hot|down|swamp` reply "switched off" and draw nothing when hidden; README, `plugin.json`, `types/index.d.ts`, `commands/effortless.md` updated; tests 237 → 244.
- `d0804da` docs: README → Develop tells new clones to run `gh repo set-default capyBearista/effortless` (gh stores it per clone in `.git/config`; a committed `.gitconfig` cannot apply on its own).
- `b8dea1a` release fork.14 (`plugin.json` version) and a handoff update.
- Outside the repo: cache-tax 2.4.2 → 2.5.1; user `settings.json` edited (see Current state).

## Investigations, attempted approaches and pitfalls

- **Native compaction facts (Claude Code 2.1.347 changelog and 2.1.337 bundle):** keeps the last API round, plus the previous round if it is 15,000 tokens or less. The "Continue … without asking the user further questions" line is added only for auto compaction. Idle compaction fires about 54 min after the last cache activity (0.9 of the 1 h TTL), and only if the context is at least 200K tokens.
- **cache-tax interaction:** its keepwarm ping comes after 50 idle minutes and idle compaction at about 54. With both on, the ping is probably wasted. No hook to delay idle compaction after a ping was found, which is why `idleCompaction` stays off.
- **`/effortless cold` must always set the cold state** (coldForced, cacheExpires, cacheLeft = 0), even when the cold alert is hidden; only the reply text depends on the alert. An early return broke the test "on a cold cache, Quick is written by Haiku…". Accepted caveat: the reply says "showing now" even when another band holds the slot.
- **Alert tests must opt in:** alerts are off by default, so tests that draw a band pass `ALERTS_ON` (`hide: 'reason'`) in `tests/effortless.test.ts`. A context test at 60% could not fail (swampAt default is 70); use 90%.
- A split commit can pass the tests while a band is broken: the AbovePrompt hook swallows a missing import into `lastRenderError`. Always compare the typecheck before and after, not only the tests.
- **Typecheck:** `tsconfig.json` was never broken. It extends `.claude-plugin/types/tsconfig.json`, which Claude Code writes only when an interactive `claude --plugin-dir .` session loads the repo (not `claude -p`, not `claude plugin test .`). Then `npx -p typescript tsc -p .` runs: 177 errors that already existed on `b8dea1a` (64 in `hooks/`, 113 in `tests/`). See README → Develop.
- `claude plugin validate . --json` lists the `$` calls the engine sees ("./register.tsx calls:"). Compare it before and after any move.
- Claude Code 2.1.321 changed `$.ui.mount`: use the `drawsNothing` helper in the tests, never `rejects.toThrow()`.
- Bench runs read `git archive HEAD`: a bench change shows only after a commit.

## Remaining work

1. **Real-app checks** (none done): change Theme and a setting in the panel and watch the accent and band update (cross-module `export let` bindings); click a level; save mode; `/compact` native and with Haiku; the Handoff & alerts card at 80 columns; a Fable session with `EFFORTLESS_LOG` set.
2. **Release:** done (`fork.14`, installed). The next bump is for the next change.
3. **Leftovers from the review (minor):** README lines about the benchmark and the "## Models" note still name versions on purpose; decide if the "## Models" sentence should be family-level.
4. **More split, only with a design change:** the render blocks, bars, bands and settings stay in `register.tsx` because they share atoms. Moving them needs store accessors (about 200 call sites), which is a rewrite, not a move.
5. **Known follow-ups:** `ICE` lives in `usage.ts` while `ICE_BG` and `ICE_EDGE` are in `svgs.ts`; `tests/effortless.test.ts` has an unused `ART_COLUMNS` import; `hooks/progress.tsx` now holds only the step model and drawing helpers, so its name is misleading; the items in `docs/known-issues.md`.
6. **Optional cleanup:** delete the three merged remote branches `feat/decision-chain`, `feat/fable-tuned-prompt` and `feat/band-and-fallbacks`.
7. **Follow-ups from PR #13:** the terminal effort row shows the judge line when `reason` is hidden; a dead `line` hide check; the README describes reply cards that no longer exist; the judge-down toast still fires when `down` is hidden (product decision).

## Resume instructions

- **Start here:** No pending next action — project state preserved. If resuming, run `git status -sb && git log --oneline -6`, then `bash tools/test.sh` (expect 244 pass).
- **Read first:** this file, `docs/known-issues.md`, `README.md` (Compact, alerts, Develop), `.claude/agent-memory-local/shared-workflow-fixer/test-harness-facts.md` before moving code.
- **Suggested skills:** `shared-workflow:systematic-debugging` for any band or compaction bug; `shared-workflow:verification-before-completion` before claims; `effortless:effortless` (`/effortless cold|swamp|hot|down`) for real-app band checks.
- **Avoid repeating:** switching the Haiku pin; deleting Haiku compaction; enabling `idleCompaction`; taking upstream changes (`-s ours` was chosen); moving atoms out of `register.tsx`; arrow helpers that take `$` in other files; calling app behaviour verified before a real-app check.
