# Deep Review Findings

**Date:** 2026-11-02
**Branch:** 004-workspace-section-tint
**Rounds:** 1
**Gate Outcome:** FAIL (one Important finding remains; it needs a design decision, see FINDING-2)
**Invocation:** quality-gate (ship pipeline)

## Summary

| Severity | Found | Fixed | Remaining |
|----------|-------|-------|-----------|
| Critical | 0 | 0 | 0 |
| Important | 2 | 1 | 1 |
| Minor | 17 | 0 | 17 |
| Notable | 3 | - | 3 |
| **Total** | **22** | **1** | **21** |

**Agents completed:** 5/5 internal (Goal Alignment skipped: no PR found), plus 2 external tools (CodeRabbit, Codex). Copilot is disabled in config.
**Agents failed:** none. The first CodeRabbit runs failed on CLI usage (`--files` is not supported, and `--base main` counted 475 files). The run that counted was against the merge base (`--base-commit 6aed945`) and reviewed exactly the 19 changed files.

## Findings

### FINDING-1
- **Severity:** Important (CodeRabbit rated it minor; raised after a regression test confirmed it)
- **Confidence:** 95
- **File:** src/corgi_setup.ts:1675-1678
- **Category:** correctness
- **Source:** coderabbit
- **Round found:** 1
- **Resolution:** fixed (round 1, commit 32b6ffc)

**What is wrong:**
The Visual flourishes short-frame fitting cut the head as `kept.slice(0, l.body - tail.length)`. When the page was only a little too tall, that head already reached into the tail, so the workspace tint's option and bar rows were drawn twice. For example, at 100x23 "Workspace tint" appeared on two rows.

**Why this matters:**
A duplicated slider in setup confuses users, and its hit rows would map two bars to one slider (FR-001, FR-003).

**How it was resolved:**
The head is now capped at the tint option's index (`Math.min(tint, l.body - tail.length)`). A new check in `src/corgi_setup.test.ts` draws the page at every height from 12 to 40 rows and asserts that each slider label and end label appears at most once. It failed before the fix and passes after.

**External tool analysis (CodeRabbit):**
> Limit the head selected from `kept` in the `fitted` calculation to entries before `tint`, while still reserving space for `tail` within `l.body`. Preserve the existing concatenation and final body-length cap so tail rows appear once and the fitted output stays within the available height.

### FINDING-2
- **Severity:** Important
- **Confidence:** 85 (numbers reproduced)
- **File:** src/palette.ts:125-139 (`sectionTint` cap)
- **Category:** external (accessibility / readability)
- **Source:** codex
- **Round found:** 1
- **Resolution:** remaining (ambiguous: design / requirement interpretation)

**What is wrong:**
At tint 100, plain workspace readings drawn in `faint` drop below the 4.5:1 contrast that docs/ui_styleguide.md requires for text tokens. The contrast on a hovered row is lower still. Reproduced numbers:

| Theme / host | faint on bg | on tint 100 | on hover at 100 | today's agent hover |
|---|---|---|---|---|
| Corgi | 5.30 | 4.24 | 3.89 | 4.42 |
| Animal Style, light host | 5.44 | 4.30 | 3.95 | 4.47 |

`faint` stays at 4.5:1 or above up to tint 74 (Corgi) and 80 (light Animal Style). `muted` on tint 100 is 5.5 to 6.2:1.

**Why this matters:**
FR-011 requires text in the tinted section to stay readable, and the styleguide puts that threshold at 4.5:1.

**Why it was not auto-fixed:**
Any fix changes a design decision the spec fixed:
- (a) Lower the "fixed maximum blend" (FR-009 design constant), or bound it by `faint` contrast. This weakens the visible separation the feature exists for (SC-002).
- (b) Draw readings in `muted` on the tint. This conflicts with the clarification that a hovered row's readings use the same colors as a plain row.
- (c) Accept the result and document it. Today's agent-row hover already drops `faint` to 4.42:1, so the codebase already accepts below-4.5 text on hover backgrounds.

Even with (a), FR-010/FR-018's halfway hover cannot keep `faint` at 4.5:1. This needs a human decision.

**External tool analysis (Codex):**
> [P2] Cap section tint using foreground contrast. With workspace tint at 100 and resource readings enabled, inactive workspaces still render readings using `faint`, but the new background reduces their contrast from 5.30:1 to 4.24:1 in Corgi and to about 4.30:1 in light Animal Style. Hover lowers it further. This falls below the UI guide's readability requirement. Bound the tint using foreground contrast, not just RGB distance from `selected`, and test the actual reading colors against tinted and hovered backgrounds.

### Minor findings (not in the fix loop)

| # | Source | File | Summary | Suggested fix |
|---|---|---|---|---|
| 3 | security | tools/sandboxes/sidebar.ts:17-20 | `Bun.serve` without a `hostname` listens on all interfaces, but the log says localhost | add `hostname: "127.0.0.1"` |
| 4 | production | src/render.ts:868-871 | Two `View.hit` calls per pointer frame (agent and workspace), and two `lists()` clones in the framed layout | hit once and derive both |
| 5 | architecture | src/corgi_setup.ts (Line tags) | Line tags `"intensity"`/`"intensity_ends"` now serve any slider | rename to `"slider"`/`"slider_ends"` |
| 6 | architecture | src/corgi_setup.ts:613-619 | `previewIntensity` is now a one-argument wrapper next to direct `previewSlider` calls | inline `previewSlider("corgi_intensity", …)` |
| 7 | architecture | src/corgi_setup.ts | Slider identity is spread across `flourish_sliders`, `Option.slider_id` and two label ternaries; the cursor index is coupled to option order | derive the slider from the option and use one label table |
| 8 | architecture | src/sidebar.ts:1103,1166 | Tint state is detected by comparing SGR strings (`section.panel !== panel`); the outline style is rebuilt by hand | return `tinted` and `outline` from `sectionStyle()` |
| 9 | architecture | src/sidebar.ts:108,1183; docs/ui_styleguide.md | The hover ratio is defined twice, so the FR-018 equality at Off is not structural; the styleguide is silent on the section tint and workspace hover | one `hoverOver(bg)` helper; update the styleguide |
| 10 | architecture | src/palette.ts:115-119 | `blend` duplicates a private helper in src/corgi_animation.ts | reuse `palette.blend` |
| 11 | architecture | src/palette.ts:125-139 | The `sectionTint` doc comment says "60% of the way to `selected`", but it blends toward `text`; the 0.02/0.25 constants are unexplained | name the constants and fix the comment |
| 12 | architecture | src/controller.ts:4108-4125 | The `workspace_tint` apply case copies the `corgi_intensity` case | merge both cases on `SliderId` |
| 13 | architecture | tools/sandboxes/sidebar.ts | Copies the fake sign-in formats, the viewer.json merge and the close-other-workspaces loop from tools/sandbox.ts and removal.ts | shared Sandbox helpers |
| 14 | test-quality | src/corgi_setup.test.ts:1345-1356 | The bright-thumb check counts thumbs and never checks which slider has it | assert the thumb's row |
| 15 | test-quality | src/sidebar.test.ts | `expectPlain` only asserts "not tinted", never "equals today's background" | compare against the tint-0 grid |
| 16 | test-quality | src/sidebar.test.ts:2065 | No foreground-color comparison backs FR-011 (`hostText` is plain text) | add a foreground grid |
| 17 | test-quality | src/sidebar.test.ts | No sidebar render test on a light palette or across a theme change | render under `palette.use("animal_style", day)` |
| 18 | test-quality | src/sidebar.test.ts | No tint/hover coverage for readings-off rows, an agents-focused box, hover on a port workspace, or hover in the drawer (a probe showed these render correctly today) | add layouts and cases |
| 19 | correctness (confidence 55) | src/controller.ts:4117-4125 | A failed save keeps the in-memory value and only shows a notice (same as the corgi slider) | comment it, or roll back on error |

## Notable Observations

### NOTABLE-1
- **File:** src/render.ts:868-871
- **Category:** correctness
- **Source:** correctness-agent
- **Description:** Workspace hover shares the agent-hover gate (`noOverlay`), so there is no workspace hover while setup is open, while the sidebar has keyboard focus, or in the workspaces drawer. The sandbox intro says "hover a workspace" without first saying to close setup.
- **Rationale:** FR-018 says "at every slider value". The drawer and focused cases follow the agent rows' existing behavior, but neither the spec nor the intro mentions them.

### NOTABLE-2
- **File:** src/corgi_setup.ts:1670-1680
- **Category:** architecture
- **Source:** architecture-agent
- **Description:** The flourishes short-frame fitting is list surgery tied to the page's exact line order. A "droppable" marker on the preview lines would make "the preview gives way first" a general rule.
- **Rationale:** Adding a third slider or reordering the page silently changes what gets dropped. FINDING-1 is an instance of this fragility.

### NOTABLE-3
- **File:** src/sidebar.test.ts:1987-2015
- **Category:** test-quality
- **Source:** test-quality-agent
- **Description:** The SC-001 golden hashes were verified to match `main` byte for byte, but re-recording them after an unrelated sidebar change would quietly turn the test into one that only matches itself.
- **Rationale:** A golden value loses its link to the baseline once it is re-recorded.

## Post-Fix Spec Coverage

The fix changed one line (it narrowed a slice) and removed no code paths. All FR-001..FR-019 implementations are unchanged, so Step 7b's removal check does not apply.

## Test Suite Results

| Round | Test Command | Exit Code | Failures | Status |
|-------|-------------|-----------|----------|--------|
| 1 | `bun typecheck.ts` + `bun test src` | 1 | 1 | passed (the one failure is pre-existing on main: "an install too old for Corgi isn't installed once a probe turns it down") |

2465 pass, 1 known pre-existing failure. The CodeRabbit re-review of the fix (`--uncommitted`) found 0 findings.

## Remaining Findings

FINDING-2 (Important, ambiguous). The choices are listed in the finding; it needs a decision from the spec owner.
