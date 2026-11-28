---
runbook_version: 1
feature: 009-copy-text-cleanup
status: passed
mode: light
steps_total: 11
step_results: passed,passed,passed,passed,passed,passed,passed,passed,passed,passed,passed
drafted_at: 35813b36
drafted_fingerprint: 266c1ecaa77145cb1864cfd5e7c1d9d502689f736b90024334dc285668908363
tested_at: 1ffc3c44
tested_fingerprint: a1eb3127295fe878854e1db23e66ceee39fd84bb04d433a65e962db649baa46d
updated: 2026-11-13
---

# Try it: Clean up copied text from mouse selections

<!-- runbook-status -->
> **Status:** passed · 11 of 11 steps (11 passed) · Mode: light · Tested at 1ffc3c44 · 2026-11-13
<!-- /runbook-status -->















## What you're testing

Dragging over indented, wrapped agent output in a Corgi pane now copies cleaned-up text: a wrapped command becomes one line, indented YAML keeps its lines but loses the shared indent, and Alt- or Ctrl-drag copies the text exactly as shown. A setting chooses whether a plain drag or a modifier drag gets the cleanup.

The journey: run the rule tests, start a throwaway Corgi from this branch, print sample output into a shell pane, drag over it with and without modifiers, check the clipboard with `pbpaste`, then switch the setting and repeat, and finally record real Claude Code output for the test examples.

## Test environment

No fixtures. Corgi runs with `./go.ts --temp`, a temporary instance separate from your own Corgi, started by you in Ghostty. It goes away when you quit it.

## Steps

### Step 1 of 11: Run the cleanup rule tests (US1, US2)

**Why this step:** Confirms the classification rules and the recorded examples pass on this branch before you try anything by hand.

**Needs:** nothing

**Run:**

```
bun test src/copy_cleanup.test.ts
```

**What you should see:** every test passes and the summary ends with `0 fail`.

**If you see something else:** a failing fixture name points at the rule that broke (command fixtures for flattening, document fixtures for dedent).

**Result:** passed (agent ran it). Expected `0 fail`; actual: `14 pass`, `0 fail`, `210 expect() calls`, `Ran 14 tests across 1 file`.

### Step 2 of 11: Start a temporary Corgi from this branch (US1)

**Why this step:** Every later step drags inside a real Corgi pane in Ghostty.

**Needs:** Step 1; run this in a Ghostty window, from the worktree root

**Run:**

```
./go.ts --temp
```

**What you should see:** Corgi opens with a shell pane; the setup or onboarding screen may show first, which you can close.

**If you see something else:** a build error means the native layer is missing; run `bun build.ts` once and retry.

**Result:** passed (user ran it in Ghostty and reported that everything worked as expected).

### Step 3 of 11: Copy a wrapped command as one line (US1)

**Why this step:** This is the main case: a long command the harness wrapped onto indented rows must paste as one line.

**Needs:** Step 2

**Do:**

1. In the Corgi shell pane, run: `printf '%s\n' 'kubectl --kubeconfig ~/.kube/home-config -n monitoring get pods -o wide --sort-by=.metadata.name --field-selector=status.phase=Running --show-labels --all-namespaces' | fold -s -w $(( $(tput cols) - 2 )) | sed 's/^/  /'`
2. Plain-drag over all the rows it printed.
3. In another terminal (or a second Corgi pane), run `pbpaste`.

**What you should see:** `pbpaste` prints the whole command on one line, with no leading spaces.

**If you see something else:** two lines mean the second row did not count as a harness wrap (the pane may be wide enough that `-o` would have fit; narrow the pane and retry); indented text means the drag was taken as a modifier drag.

**Result:** Runbook corrected (FR-026). The first version printed two short lines with `printf`, which no harness had wrapped; on a wide pane `-o` fits on the first row, so the copy was correctly dedented, not flattened: `kubectl --kubeconfig ~/.kube/home-config -n monitoring get pods` / `  -o wide --sort-by=.metadata.name`. The step now wraps the command at the pane width with `fold`. Rerun pending. Rerun with the corrected command: passed (user ran it in Ghostty and reported that everything worked as expected).

### Step 4 of 11: Copy indented YAML with its nesting intact (US2)

**Why this step:** Documents must keep their lines and relative indentation; flattening YAML would be a failure.

**Needs:** Step 2

**Do:**

1. In the shell pane, run: `printf '  spec:\n    replicas: 3\n    template:\n      metadata:\n        name: web\n'`
2. Plain-drag from the `s` of `spec:` to the end of `name: web`.
3. Run `pbpaste` and then `pbpaste | yq .spec.replicas`.

**What you should see:** `pbpaste` shows five lines starting with `spec:` at column 0 and `replicas: 3` indented by two spaces; `yq` prints `3`.

**If you see something else:** one line means the data guard failed; every line at column 0 means the first line was treated as mid-line.

**Result:** passed (user ran it in Ghostty and reported that everything worked as expected).

### Step 5 of 11: Keep separate short commands separate (US2)

**Why this step:** Two commands on their own lines must not be glued into one.

**Needs:** Step 2

**Do:**

1. In the shell pane, run: `printf '  cd /tmp\n  ls -la\n'`
2. Plain-drag over both lines and run `pbpaste`.

**What you should see:** two lines, `cd /tmp` and `ls -la`, both without the indent.

**If you see something else:** `cd /tmp ls -la` on one line means the line break was wrongly taken as a harness wrap.

**Result:** passed (user ran it in Ghostty and reported that everything worked as expected).

### Step 6 of 11: Get the raw text with Alt-drag (US3)

**Why this step:** When the guess is wrong you need the text exactly as shown.

**Needs:** Step 3

**Do:**

1. Hold Alt (Option) and drag over the same two command rows as in Step 3.
2. Run `pbpaste`.

**What you should see:** two lines with their leading spaces, exactly as on screen.

**If you see something else:** a single line means Ghostty did not pass Alt with the drag (check Ghostty's Option-drag setting); nothing copied means Ghostty kept the drag for its own rectangle selection.

**Result:** passed (user ran it in Ghostty and reported that everything worked as expected).

### Step 7 of 11: Get the raw text with Ctrl-drag (US3)

**Why this step:** Ctrl is the second raw-copy modifier; on macOS it may arrive as a right-click instead.

**Needs:** Step 3

**Do:**

1. Hold Ctrl and drag over the same two command rows.
2. Run `pbpaste`.

**What you should see:** two lines with their leading spaces, as in Step 6.

**If you see something else:** Corgi's pane menu opening means Ghostty turned the Ctrl press into a right-click; record that, since SC-003 then documents Ctrl-drag as unavailable on macOS.

**Result:** passed (user ran it in Ghostty and reported that everything worked as expected). Ctrl-drag reached Corgi as a modifier drag; Ghostty did not turn it into a right-click (SC-003).

### Step 8 of 11: Swap the defaults with "With modifier" (US4)

**Why this step:** The setting lets you ask for cleanup explicitly instead of getting it on every drag.

**Needs:** Step 3

**Do:**

1. Open Corgi setup and set **Copy cleanup** to **With modifier**.
2. Plain-drag over the Step 3 command rows and run `pbpaste`.
3. Alt-drag over the same rows and run `pbpaste`.

**What you should see:** the plain drag gives the two indented rows as shown; the Alt-drag gives the single cleaned line.

**If you see something else:** no change after switching means the controller did not pick up the preference.

**Result:** passed (user ran it in Ghostty and reported that everything worked as expected).

### Step 9 of 11: Turn cleanup off (US4)

**Why this step:** "Off" must leave every copy raw.

**Needs:** Step 8

**Do:**

1. In Corgi setup, set **Copy cleanup** to **Off**.
2. Plain-drag and then Alt-drag over the Step 3 command rows, running `pbpaste` after each.
3. Set the option back to **On drag** when done.

**What you should see:** both copies show the two indented rows exactly as on screen.

**If you see something else:** a cleaned line means the "Off" value is not read; check `copy_cleanup` in the viewer preferences file of the temporary instance.

**Result:** passed (user ran it in Ghostty and reported that everything worked as expected).

### Step 10 of 11: Record real Claude Code output for the test examples (US1)

**Why this step:** The test examples were hand-made; real harness output checks that the wrap margin and the command rules hold for what Claude Code actually prints (SC-001, FR-003a).

**Needs:** Step 2

**Do:**

1. Open a new Claude Code pane in the temporary Corgi and ask: `Show me, without running it, one kubectl command over 150 characters that lists pods across all namespaces with custom columns, as a shell code block.`
2. In the same pane, type `! tput cols` and press Enter to show the pane width.
3. Alt-drag over the whole command exactly as Claude Code shows it, then in a shell run: `pbpaste > specs/009-copy-text-cleanup/.walkthrough/claude-raw-1.txt`
4. Plain-drag over the same rows, then run: `pbpaste > specs/009-copy-text-cleanup/.walkthrough/claude-clean-1.txt`
5. Repeat once with a YAML answer (ask for a small Kubernetes Deployment manifest), saving to `claude-raw-2.txt` and `claude-clean-2.txt`.

**What you should see:** `claude-raw-1.txt` holds two or more indented rows; `claude-clean-1.txt` holds the same command as one line. `claude-raw-2.txt` holds indented YAML; `claude-clean-2.txt` holds the same YAML with the shared indent removed.

**If you see something else:** a command that stays on several lines in `claude-clean-1.txt` means Claude Code wraps earlier than the wrap margin assumes; note the pane width from the `tput cols` output so the margin can be recalibrated.

**Result:** failed (user ran it in Ghostty). The YAML pair matched: `claude-clean-2.txt` is the manifest with the shared indent removed and nesting intact. The command pair did not: Claude Code split a long `custom-columns='...'` word at the pane edge (`NAM` / `E:`, `.s` / `tatus`), and `claude-clean-1.txt` came out as one line with spaces at both splits, because rows were only joined without a space for words containing `/`. Fixed in 1ffc3c44 (any split word wider than a row is rejoined). `! tput cols` inside Claude Code printed 80 because it runs without a terminal; a shell pane in the same tab showed 110, and Claude Code's prose wraps near column 107, so the kubectl rows were printed while the pane was 88 wide. Retried after the fix: the user restarted the temporary Corgi from 1ffc3c44, asked Claude Code for the long kubectl command again and plain-dragged over it; `pbpaste` showed one line with no stray spaces at the split words. Now passed.

### Step 11 of 11: Turn the recordings into test examples (US1, US2)

**Why this step:** Recorded examples replace the hand-made ones as evidence for SC-001 and calibrate `wrap_margin`.

**Needs:** Step 10

**Run:**

```
ls -l specs/009-copy-text-cleanup/.walkthrough/claude-raw-1.txt specs/009-copy-text-cleanup/.walkthrough/claude-clean-1.txt specs/009-copy-text-cleanup/.walkthrough/claude-raw-2.txt specs/009-copy-text-cleanup/.walkthrough/claude-clean-2.txt
```

**What you should see:** four non-empty files. The agent then converts them into fixtures under `src/fixtures/copy_cleanup/` (with the pane width from Step 10), reruns `bun test src/copy_cleanup.test.ts`, and reports whether `wrap_margin` needs to change.

**If you see something else:** a missing or empty file means that copy did not reach the clipboard; repeat that part of Step 10.

**Result:** passed (agent ran it). All four files existed and were non-empty. They became `src/fixtures/copy_cleanup/commands/recorded_claude_custom_columns.txt` (width 88) and `documents/recorded_claude_deployment.txt`. `bun test src/copy_cleanup.test.ts`: 14 pass, 0 fail; with the old `/`-only rule the recorded command fixture fails (`command fixtures flatten to one line when cleaned`). `wrap_margin` stays 0.

## Not covered here

- A second viewer following a setting change within a second (SC-005): needs two viewers attached to the same temporary Corgi; covered by the controller tests instead.
- Recording Codex output: only Claude Code is recorded here.
- Shift+Alt and Shift+Ctrl drags in a mouse-capturing app (FR-013a): covered by controller tests.

## Coverage

- US1 (wrapped command as one line): Steps 1, 3, 10, 11.
- US2 (indented document keeps structure): Steps 1, 4, 5.
- US3 (raw copy with Alt or Ctrl): Steps 6, 7.
- US4 (choose when cleanup happens): Steps 8, 9; multi-viewer follow-up not covered (see above).

## Results

11 steps: 11 passed, 0 failed, 0 skipped. Plain drags flatten harness-wrapped commands and dedent YAML; separate short commands stay separate; Alt- and Ctrl-drag copy raw text in Ghostty; the Copy cleanup setting switches between On drag, With modifier and Off. Real Claude Code output exposed one bug (a split word without `/` got a space), fixed in 1ffc3c44, covered by a recorded fixture, and confirmed by a re-drag in a rebuilt Corgi.
