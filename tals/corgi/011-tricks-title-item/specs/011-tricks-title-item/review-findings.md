# Deep Review Findings

**Date:** 2026-11-22
**Branch:** 011-tricks-title-item (base upstream/tricks 2f0c206d, change uncommitted)
**Rounds:** 2 fix rounds (plus a pre-review compliance fix pass)
**Gate Outcome:** PASS
**Invocation:** quality-gate (ship pipeline, ask=never)

## Summary

| Severity | Found | Fixed | Remaining |
|----------|-------|-------|-----------|
| Critical | 0 | 0 | 0 |
| Important | 8 | 7 | 0 (1 rejected as false positive) |
| Minor | 10 | 2 | 8 |
| Notable | 3 | - | 3 |
| **Total** | **21** | **9** | **11** |

**Agents completed:** 5/6 internal (Goal Alignment skipped: no PR) + CodeRabbit + Codex; Copilot skipped (disabled in config)
**Agents failed:** none

Pre-review spec compliance fixes (Stage 1, before the agents ran):
- `corgi.draw(key, { kind: "title", content | lines | children | anchor })` silently dropped the layout; it now throws `InvalidTitle` (FR-004a).
- A reply synthesized locally for queued controls re-marked the home daemon's held drawings as current after a reconnect; the flag is now restored for such replies (FR-022).

## Findings

### FINDING-1
- **Severity:** Important
- **Confidence:** 85
- **File:** src/machine_connection.ts (snapshot branch of `step()`), src/server.ts (`session.snapshot`), src/protocol.ts
- **Category:** correctness / production-readiness
- **Source:** correctness-agent (also reported by: production-readiness-agent)
- **Round found:** 1
- **Resolution:** fixed (round 1)

**What is wrong:** Only the shown machine opens a viewer stream; other machines poll `session.snapshot`, which carried no trick drawings. When the home daemon dropped while another machine was shown, `tricks_current` went false and never came back until the user switched to the home machine. A viewer started on a remote machine (`--machine`/`CORGI_MACHINE`) never received the home daemon's items at all.

**Why this matters:** FR-022 and US2 scenario 4 require the home daemon's items whichever machine is shown, returning with the daemon's next drawing list. A voice indicator would vanish after any sleep, network blip or daemon reload while a remote machine is shown.

**How it was resolved:** `session.snapshot` replies now add an optional `tricks` list (additive, defaulted; `protocol.schema` records the reply as `any`, so no fixture or version change). In the polling branch, the home endpoint (`view.machines[0]`) takes `tricks.views(snapshot.tricks)` and sets `tricks_current = true`; other machines are untouched. Tests: `src/machine_connection.test.ts` (two new tests, mutation-checked), `src/server.test.ts`. docs/tricks.md compatibility note updated.

### FINDING-2
- **Severity:** Important
- **Confidence:** 80
- **File:** src/trick_runner.ts (`title()`, new `cells()`)
- **Category:** correctness
- **Source:** correctness-agent (also reported by: codex)
- **Round found:** 1 (refined in round 2 after re-review)
- **Resolution:** fixed (rounds 1 and 2)

**What is wrong:** The code-trick runner validated title width with `Bun.stringWidth` (grapheme widths) while the daemon uses Ghostty codepoint widths. `"🇩🇪🇩🇪"` passed in the runner (4) but the daemon measured 8, and its id-less rejection crashed the whole trick; `"⚠️⚠️⚠️"` was refused locally though the daemon accepts it.

**Why this matters:** FR-004a requires `TitleTooWide` thrown synchronously from `corgi.draw` with prior drawings intact.

**How it was resolved:** `cells()` sums per codepoint: regional indicators 2, `\p{Mn}`/`\p{Me}` 0, `\p{Mc}` 1, otherwise `Bun.stringWidth`. Against `text.displayWidth` over U+0020..U+2FFFF, assigned-codepoint mismatches dropped to 10 wider / 19 narrower (was 11 / 89, and the keycap U+20E3 case from the re-review is now exact). Test compares `cells` with `displayWidth` on flags, ZWJ, VS16, keycap and Devanagari samples.

### FINDING-3
- **Severity:** Important
- **Confidence:** 95
- **File:** src/trick_runner.ts:224
- **Category:** external
- **Source:** codex (also reported by: coderabbit, severity major)
- **Round found:** 1
- **Resolution:** fixed (round 1)

**What is wrong:** The Stage 1 fix cast `TitleDrawing` straight to `Record<string, unknown>`, which fails `bun typecheck.ts` with TS2352.

**Why this matters:** It blocks the repository's typecheck.

**How it was resolved:** Cast through `unknown`.

**External tool analysis (CodeRabbit):**
> `TitleDrawing` is an interface, so it has no implicit string index signature. The `Record<string, unknown>` assertion is then rejected in both comparability directions, and TypeScript reports TS2352. Cast through `unknown` first; runtime behavior is unchanged.

### FINDING-4
- **Severity:** Important
- **Confidence:** 90
- **File:** src/machine_connection.ts, src/viewer.ts (writers of `tricks_current`)
- **Category:** test-quality
- **Source:** test-quality-agent
- **Round found:** 1
- **Resolution:** fixed (round 1)

**What is wrong:** Only the reader of `tricks_current` was tested (by assigning the flag directly); deleting the status-setter clear or the synthetic-reply restore left every test green.

**Why this matters:** FR-022's disconnect/reconnect behavior rests entirely on those writers.

**How it was resolved:** New test drives a fake daemon through poll, drop (`status = "connecting"`), reconnect, stream open, and a locally synthesized controls reply. Removing either the restore or the snapshot-path update makes it fail (verified by mutation).

### FINDING-5
- **Severity:** Important
- **Confidence:** 85
- **File:** src/render.ts (`side.title_inert`), FR-016a
- **Category:** test-quality
- **Source:** test-quality-agent
- **Round found:** 1
- **Resolution:** fixed (round 1)

**What is wrong:** The render-level wiring that makes items inert over a dimmed sidebar, and the menu/dialog half of FR-016a, had no test.

**How it was resolved:** `src/render.test.ts` renders a pressable item normally (one hit), over a dimmed sidebar and under a name dialog (still drawn left of `[ + ]`, no hits). Mutating `title_inert` to `false` fails the test.

### FINDING-6
- **Severity:** Important
- **Confidence:** 75
- **File:** src/trick_host.ts (`tricks.command(value, text.displayWidth)`), tests/tricks.test.ts
- **Category:** test-quality
- **Source:** test-quality-agent
- **Round found:** 1
- **Resolution:** fixed (round 1)

**What is wrong:** Nothing checked that a raw program receives `TitleTooWide` / `TitleExists` as command errors through the daemon; dropping the measure argument would compile and pass.

**How it was resolved:** The raw title integration test now sends a 5-cell title and a second title key with ids and asserts the two errors, with the first item still drawn. Passes against `dist/corgi-test`.

### FINDING-7
- **Severity:** Important
- **Confidence:** 85
- **File:** src/controller.ts (`titleTricks()`, `trick-press`)
- **Category:** correctness (regression from FINDING-1 fix)
- **Source:** fix-round re-review
- **Round found:** 2
- **Resolution:** fixed (round 2)

**What is wrong:** After FINDING-1, items restored through polling could be focused and clicked while the home machine had no viewer id (never attached, or a non-resumed reconnect while away); the press handler then silently did nothing.

**How it was resolved:** `titleTricks()` drops `action`/`slot` while `home.viewer_id` is 0, so such items show but take no clicks or focus until the daemon knows the viewer. Tests in `src/controller.test.ts` and `src/machine_connection.test.ts`; docs/tricks.md says so.

### FINDING-8
- **Severity:** Important (as reported)
- **Confidence:** 75
- **File:** src/sidebar.ts:1645
- **Category:** external
- **Source:** codex
- **Round found:** 1
- **Resolution:** rejected (false positive)

**What is wrong (claimed):** Title hits stay enabled while a normal menu or name dialog is open.

**Why rejected:** `render.frame` empties `controls.hits` whenever `noOverlay(u)` is false, which covers `menu`, `dialog` (the name dialog), `tab_menu`, `port_menu`, sidebar focus and the rest; the controller's click path reads those filtered hits. The new render test (FINDING-5) demonstrates no title hit under a name dialog.

### FINDING-9
- **Severity:** Minor
- **Confidence:** 80
- **File:** src/render.ts:887 (`side.title_items` assigned after `side.hit()`)
- **Category:** architecture
- **Source:** architecture-agent
- **Resolution:** fixed (round 1): assigned with the other sidebar fields before the create-button hover hit test.

### FINDING-10
- **Severity:** Minor
- **Confidence:** 70
- **File:** src/controller.ts (`titleTricks()` cost)
- **Category:** production-readiness
- **Source:** production-readiness-agent
- **Resolution:** partly fixed (round 2): the cheap `tricks_current` check now runs before `presence()`. Caching the list per frame remains.

### FINDING-11 to FINDING-18 (Minor, remaining)
- **architecture:** title-row columns (`[ + ]` at `width - 8/11`, title start `1 : 5`) are now written in `titleLayout`, `hit`, `drawTitle` and `workspaceScope`; extract `plusX()` / `titleStart()` helpers.
- **architecture:** `tricks.titleWidth` and `trickUi.width` implement the same formula; keep one.
- **architecture:** the layout-field list for `InvalidTitle` is duplicated in `tricks.view()` and `Runner.title()`; export one constant.
- **architecture:** the title press branch in `trick-press` duplicates the generic owner path; fold into one call site with a "switch machine" flag.
- **architecture:** `drawTitle`'s `again` flag overlaps `title_inert`, and its comment says icons are already placed while the code merges them.
- **test-quality:** no controller-level test that a stale title press (item removed) sends nothing.
- **test-quality:** the width sweep in `sidebar.test.ts` does not assert the scope-selector drop boundary, or that item cells hit-test as `none` at every width and in the plain view.
- **test-quality:** the home-only test does not render a frame while the remote machine is shown to prove its title view is neither drawn nor registered.

## Notable Observations

### NOTABLE-1
- **File:** src/machine_connection.ts, src/viewer.ts, src/machine.ts
- **Category:** architecture
- **Source:** architecture-agent
- **Description:** `tricks_current` is owned by three places: the status setter, `viewer.receive`, and save/restore around synthesized replies, now plus the snapshot path.
- **Rationale:** A future caller that builds a reply and passes it to `receive` must remember the restore; an explicit `fromDaemon` parameter would make that impossible to forget.

### NOTABLE-2
- **File:** src/trick_runner.ts (`cells()`)
- **Category:** architecture
- **Source:** architecture-agent, correctness-agent
- **Description:** The runner has no native width table, so a few rare codepoints still measure differently from the daemon; a daemon-side rejection of an id-less `ui.set` still ends the code trick.
- **Rationale:** Sharing Ghostty's table with the runner, or making daemon rejections of title sets non-fatal, would close the gap fully.

### NOTABLE-3
- **File:** specs/011-tricks-title-item/spec.md (FR-023)
- **Category:** goal-alignment (spec wording)
- **Source:** fix-round re-review
- **Description:** FR-023 says title items travel on the viewer trick-drawing channel; the FINDING-1 fix adds a second, additive carrier (`session.snapshot.tricks`) for a home machine that is polled rather than streamed.
- **Rationale:** Spec evolution candidate: reword FR-023 (and the compatibility note) to cover the snapshot field.

## Post-Fix Spec Coverage

No implementation code was removed by the fix rounds (additions and in-place edits only), so Step 7b was not required. Spot check: FR-001 to FR-026 implementations remain in src/tricks.ts, src/trick_host.ts, src/trick_runner.ts, src/sidebar.ts, src/render.ts, src/controller.ts, src/machine_connection.ts, docs/tricks.md and assets/corgi-tricks-skill.md.

## Test Suite Results

| Round | Command | Result |
|-------|---------|--------|
| Baseline | `bun test src` | 3886 pass, 0 fail |
| 1 | `bun typecheck.ts`, `bun format.ts --check`, `bun test src` | clean, clean, 3891 pass, 0 fail |
| 1 | `bun build.ts --test && bun integration.ts tricks --jobs 1` | 18 pass, 1 fail (`test_filtered_firehose_rpc_errors_store_and_crash_cleanup`, fails on the unmodified base too) |
| 2 | `bun typecheck.ts`, `bun format.ts --check`, `bun test src` | clean, clean, 3887 pass, 4 fail: 5 s timeouts in `src/review/panel.test.ts` (3) and `src/trick_watch.test.ts` (1) under load average ~7 |

The round 2 failures are environmental: `trick_watch.test.ts` passes on rerun, and `panel.test.ts` imports none of the changed modules except `protocol.ts`, where only a type changed. It passed in the two earlier full runs. Its timeouts reproduce even when run alone while the machine is loaded.

## Remaining Findings

No Critical or Important findings remain. The eight Minor findings above are refactors and extra test coverage that a human can pick up, or that can go to the upstream PR review.
