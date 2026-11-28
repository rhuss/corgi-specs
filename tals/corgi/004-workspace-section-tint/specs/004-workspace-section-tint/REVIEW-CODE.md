# Code Review: Workspace Section Tint

**Spec:** specs/004-workspace-section-tint/spec.md
**Date:** 2026-11-02
**Reviewer:** Claude (speckit.spex-gates.review-code)
**Diff:** `git diff main...HEAD` (4 commits: a519ea2, 8f4d2f6, aa7c201, ca7f4b2)

## Compliance Summary

**Overall Score: 100%**

- Functional Requirements: 19/19 (100%)
- Error Handling: 1/1 (100%)
- Edge Cases: 14/14 (100%)
- Success Criteria: 5/5 (100%, SC-005 is a manual check supported by the sandbox intro)

Verification: `bun typecheck.ts` clean; `bun test` on sidebar, palette, preferences, corgi_setup, render and controller tests: 304 pass, 0 fail.

## Detailed Review

### Functional Requirements

| FR | Implementation | Status | Notes |
|----|----------------|--------|-------|
| FR-001 slider on Visual flourishes, below corgi brightness | src/corgi_setup.ts (flourishes lines, after the corgi preview) | Compliant | Lead text "Workspace section background." plus the "Workspace tint" option and its bar and ends rows. |
| FR-002 0..100, "Off" at 0 | src/corgi_setup.ts `intensity_ends` (per-slider "100 Strong"), option `slider` value | Compliant | Same option rendering as the corgi slider. |
| FR-003 keys and drag, cursor picks the slider, up/down moves | src/corgi_setup.ts `sliderKey`, `flourish_sliders[this.cursor]`, `hit` sets cursor, `dragSlider`/`finishSlider`; src/controller.ts | Compliant | Bright thumb only on the slider under the cursor; End hint reads "strong" for the tint. |
| FR-004 default 0 | src/preferences.ts `workspace_tint = 0` | Compliant | |
| FR-005 Off renders as today | src/sidebar.ts `sectionStyle()` returns the module `panel`; tint branches gated on `section.panel !== panel` | Compliant | Locked by recorded SHA-256 of pre-feature output in five layouts. |
| FR-006 every plain cell of the section tinted, incl. empty rows, drawer list | src/sidebar.ts `drawFrame` row fill, `drawWorkspaces` uses `plain` | Compliant | Cell-level background grid test covers rows 0..12 and the drawer. |
| FR-007 agent section, rule, border column, scrollbar, frame keep background; focus outline on tint | src/sidebar.ts border `(tinted ? panel : "")`, `outline` carries `bg`, `drawBox` edges | Compliant | Tested on columns 0 and 27 and rows 13..29. |
| FR-008 blend toward text color | src/palette.ts `sectionTint` (`blend(bg, text, t)`) | Compliant | |
| FR-009 monotonic, fixed max, distance ordering, all themes + dark/light host | src/palette.ts `sectionTint` cap = min(0.25, max(0.02, 0.6 * dist(bg, selected) / span)) | Compliant | palette.test.ts checks every built-in theme on no host, a night and a day host, plus monotonicity 0..100. |
| FR-010 selected/dragged keep background; hover halfway | src/sidebar.ts `hovered = !tinted && ...`, `hover = mix(section.bg, selected, 50)` | Compliant | |
| FR-011 foregrounds unchanged | src/sidebar.ts | Compliant | Test asserts host text identical to the untinted render. |
| FR-012 live preview while adjusting | src/render.ts `previewSlider("workspace_tint")` | Compliant | |
| FR-013 saved and restored | src/controller.ts `applySetup` case, `preferences.update` | Compliant | |
| FR-014 invalid saved value reads Off | src/preferences.ts `readExisting` | Compliant | Tested with -1, 101, 2.5, "50", null, true. |
| FR-015 translatable text | locales/{ja,ko,ru,zh}.json, src/i18n.generated.ts | Compliant | All four catalogs updated. |
| FR-016 `sidebar` sandbox | tools/sandboxes/sidebar.ts | Compliant | Four workspaces, five fake agents driven to work/block/stop/idle, real `Bun.serve` listener, readings on, intro steps. |
| FR-017 reference docs | docs/reference.md, "Settings and troubleshooting" | Compliant | |
| FR-018 workspace row hover at every value | src/render.ts `workspaceIndexAt`, src/sidebar.ts `drawWorkspaces` | Compliant | At Off equals agent `hover_rgb` (tested). |
| FR-019 list value shows corgi brightness | src/corgi_setup.ts `value("flourishes")` unchanged | Compliant | |

### Error Handling

- Invalid hand-edited preference (FR-014): falls back to 0 without resetting other preferences. Compliant.
- Save failure in `applySetup`: surfaces through `this.notice`, same as the corgi slider. Compliant.

### Edge Cases

Workspaces drawer, agents drawer, hidden sidebar (early return at width 0), framed layout, split rule, right border column, rows spanning the section edge, row animations (agent list only), theme changes (tint computed per draw), non-truecolor (uses `bgRgb` like `hover_bg`), invalid values, hovering the active workspace, readings and port hover on top of row hover, several viewers (per-viewer prefs): all Compliant.

### Extra Features (Not in Spec)

- `palette.blend` and `palette.dist` helpers: support FR-009; helpful.
- Flourishes page short-frame fitting keeps the tint slider by dropping the corgi preview first: needed so the slider stays reachable on short terminals; helpful.

### Spec-Declared Constants

Spec has no `## Constants` section; check skipped.

## Conclusion

Spec compliance is 100%. Proceeding to deep review.

## Deep Review Report

**Gate:** FAIL after fix round 1. One Important finding remains, and it needs a design decision. No Critical findings.
**Details:** [review-findings.md](review-findings.md)

| Agent | Found | Fixed | Remaining | Status |
|---|---|---|---|---|
| Correctness | 2 (1 Minor, 1 Notable) | 0 | 2 | completed |
| Architecture & Idioms | 10 (9 Minor, 1 Notable) | 0 | 10 | completed |
| Security | 1 Minor | 0 | 1 | completed |
| Production Readiness | 1 Minor | 0 | 1 | completed |
| Test Quality | 6 (5 Minor, 1 Notable) | 0 | 6 | completed |
| Goal Alignment | 0 | 0 | 0 | skipped (no PR found) |
| CodeRabbit (external) | 1 (raised to Important) | 1 | 0 | completed (against merge base 6aed945) |
| Copilot (external) | 0 | 0 | 0 | skipped (disabled in config) |
| Codex (external) | 1 Important | 0 | 1 | completed |
| Test Suite (regression) | 0 | 0 | 0 | passed (only the known pre-existing failure) |
| **Total** | **22** | **1** | **21** | |

MVP: Architecture & Idioms (10 findings)

**Fix applied:**
1. Each Visual flourishes slider is now drawn once in mid-height frames. The workspace tint's option and bar were duplicated at heights such as 23 rows. The fix is commit 32b6ffc, with a regression check that covers heights 12 to 40. (CodeRabbit)

**Remaining Important (ambiguous, design):**
- `faint` readings on the tint at 100 reach 4.24:1 (Corgi) and 4.30:1 (light Animal Style), and 3.89:1 on a hovered row. The styleguide asks for 4.5:1. The options are to lower or contrast-bound the FR-009 maximum, to use `muted` readings on the tint (this conflicts with the hover clarification), or to accept it (today's agent hover already sits at 4.42:1). (Codex, src/palette.ts:125-139)

**Post-fix spec coverage:** 19/19 requirements verified. No code was removed.
**Notable observations:** 3 captured to brainstorm/idea-inbox.md.

## Resolution after report (2026-11-02)

- Readings contrast at 100% tint (Important, Codex): fixed in a29deb3 per user decision. While the tint is on, readings and the status separator use `muted` (6.15:1 on tint, 5.65:1 hovered, Corgi theme). Tint off is unchanged.
- Gate outcome after resolution: PASS (no Critical or Important findings open; 17 Minor findings remain as recorded).
