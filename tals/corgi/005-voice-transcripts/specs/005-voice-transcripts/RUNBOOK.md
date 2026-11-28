---
runbook_version: 1
feature: 005-voice-transcripts
status: drafted
mode: light
steps_total: 10
step_results: pending,pending,pending,pending,pending,pending,pending,pending,pending,pending
drafted_at: e5c8987
drafted_fingerprint: eea153284256621e8a0c276bc2568fdb1b0af793607fc0baf380b6434974b565
tested_at:
tested_fingerprint:
updated: 2026-11-02
---

# Try it: Voice transcript recording

<!-- runbook-status -->
> **Status:** drafted · 0 of 10 steps · Mode: light · Drafted at e5c8987 · 2026-11-02
<!-- /runbook-status -->

## What you're testing

`corgi voice` can now write what you say to a text file while dictation keeps
working. This journey builds the branch, starts voice mode with a throwaway
transcript folder, records a short monologue, and checks the file after each
change: contributions split by pauses, recording while muted, pausing, the
reading view, stopping and appending, and quitting while passages are still
being transcribed.

Order of the journey: automated checks, build, scratch folder, start a
recording, speak and inspect the file, mute, pause and resume, reading view,
stop and append, quit while recording.

You need two terminals: one for the `corgi voice` window (call it the voice
terminal) and one for the checks (the check terminal). Run steps 1 to 3 in the
check terminal, and keep it open.

## Test environment

No fixtures are started for this walkthrough. It reuses what is already on
your machine:

- A running Corgi runtime with a focused pane that can receive typed text
  (any shell pane is fine).
- whisper.cpp, ffmpeg and a finished `corgi voice setup`.
- A microphone the terminal app may use.

## Steps

### Step 1 of 10: Run the automated checks (US1, US2, US3, US4, US5)

**Why this step:** the unit tests cover the rules a short manual session
can't reach (append edge cases, file modes, settings fallbacks, timing hand-over).

**Needs:** nothing.

**Run:**

```
bun test src/voice && bun typecheck.ts
```

**What you should see:** every voice test passes (`0 fail` in the summary),
then the typecheck finishes without errors.

**If you see something else:** a failing voice test points at a regression in
the file that test covers; a typecheck error usually means a stale `bun install`.

**Result:**

### Step 2 of 10: Build the binary (US1)

**Why this step:** the manual steps run the branch's own `corgi`, not the one on
your PATH.

**Needs:** Step 1.

**Run:**

```
bun build.ts --no-native && ./dist/corgi --help | rg -F -- "--transcripts"
```

**What you should see:** the build finishes, and the help line for
`corgi voice` lists `[--transcripts DIR]`.

**If you see something else:** no `--transcripts` line means `./dist/corgi` is
an older build; a build error about native code means the native libraries were
never built in this worktree (run `bun build.ts` once without `--no-native`).

**Result:**

### Step 3 of 10: Create a throwaway transcript folder (US5)

**Why this step:** keeps the test files out of your real transcript folder, and
exercises the `--transcripts` flag.

**Needs:** Step 2, in the check terminal.

**Run:**

```
export T="$(mktemp -d)/transcripts" && echo "$T"
```

**What you should see:** a path ending in `/transcripts`. The folder does not
exist yet; voice mode creates it.

**If you see something else:** an empty line means the `export` failed; run it
again.

**Result:**

### Step 4 of 10: Start voice mode and a recording (US1, US5)

**Why this step:** the filename prompt, the folder flag and the REC indicator are
the entry point to everything else.

**Needs:** Step 3. Copy the path that Step 3 printed.

**Do:**

1. In the voice terminal, run `./dist/corgi voice --transcripts PATH-FROM-STEP-3`
   from the worktree folder.
2. Press `r`.
3. Look at the prompt, then press Enter to accept the suggested name.

**What you should see:** the prompt suggests
`transcript-YYYY-MM-DDTHH-MM-SS.txt` with the current local time, and the line
under it shows the full path inside the Step 3 folder. After Enter, the Mode row
shows a red `● REC`, the history shows `○ recording started: PATH`, and the
footer lists `r`, `R` and `v`.

**If you see something else:** `✗ recording not started: REASON` means the
folder could not be created; a narrow window may hide the Mode row, so widen it.

**Result:**

### Step 5 of 10: Speak and inspect the file (US1)

**Why this step:** shows one passage per line and the blank line that marks a
new contribution after a long pause.

**Needs:** Step 4.

**Do:**

1. Say two short sentences with about a one second pause between them.
2. Stay silent for at least three seconds.
3. Say a third sentence, and wait until it shows in the history.
4. In the check terminal, run the command below.

**Run:**

```
cat -e "$T"/transcript-*.txt && stat -f '%Sp %N' "$T" "$T"/transcript-*.txt
```

**What you should see:** three text lines, each ending in `$`, with an empty
`$` line before the third and none at the top. The folder shows `drwx------`
and the file `-rw-------`. The same sentences were typed into the focused
Corgi pane.

**If you see something else:** all three on one contribution means the gap was
under `pause_break` (2 s); a blank line between the first two means the one
second pause was heard as longer than 2 s, so try again with a shorter one.

**Result:**

### Step 6 of 10: Record while muted (US2)

**Why this step:** muting stops typing but must keep the transcript growing.

**Needs:** Step 5.

**Do:**

1. In the voice window, press `m`.
2. Say one sentence and wait until it shows in the history.
3. Press `m` again to unmute.
4. In the check terminal, run the command below.

**Run:**

```
tail -n 2 "$T"/transcript-*.txt
```

**What you should see:** the history row reads
`● TEXT · recorded, not typed (muted)`, nothing new appears in the focused
Corgi pane, and the muted sentence is the last line of the file.

**If you see something else:** the sentence typed into the pane means mute did
not reach the runtime; the sentence missing from the file means muted audio was
dropped despite the recording.

**Result:**

### Step 7 of 10: Pause and resume (US3)

**Why this step:** paused speech is still typed but must not be written, and the
first passage after resume starts a new contribution.

**Needs:** Step 6.

**Do:**

1. Press `r`. The Mode row shows `⏸ paused` and the history `○ paused`.
2. Say "this should not be in the file" and wait for the history row.
3. Press `r` again. The history shows `○ resumed` and `● REC` returns.
4. Right away, say one more sentence and wait for it.
5. In the check terminal, run the command below.

**Run:**

```
rg -c "should not be in the file" "$T"/transcript-*.txt; tail -n 3 "$T"/transcript-*.txt
```

**What you should see:** `rg` prints nothing (no match), the paused sentence was
typed into the pane, and the file ends with a blank line followed by the
sentence said after the resume.

**If you see something else:** a match means paused passages are written; no
blank line before the last sentence means the resume break is missing.

**Result:**

### Step 8 of 10: Read the conversation (US4)

**Why this step:** the reading view is the in-window way to follow a recording,
including follow and scroll-back.

**Needs:** Step 7.

**Do:**

1. Press `v`.
2. Press `k` a few times to scroll up, then say a sentence.
3. Press `G`, then `Esc`.

**What you should see:** one block per contribution, each with an `HH:MM:SS`
start time and a `▌` bar that alternates green and warm. The paused sentence is
missing and the muted one is there. After scrolling up, the footer shows
`1 new below · G`; `G` jumps to the bottom and follows again; `Esc` returns
to the history.

**If you see something else:** "The reading view needs a recording: press r"
means the recording is no longer active; the same color on two blocks in a row
means the alternation is off.

**Result:**

### Step 9 of 10: Stop, then append to the same file (US1)

**Why this step:** stopping must close the file cleanly, and choosing an existing
name must append, never overwrite.

**Needs:** Step 8.

**Do:**

1. Press `R`. `● REC` disappears and the history shows `○ stopped: PATH`.
2. Press `r`, press Backspace until the field is empty, and type the same file
   name as before (shown in the stopped row).
3. Read the line under the field, press Enter, say one sentence, then press `R`.
4. In the check terminal, run the command below.

**Run:**

```
ls "$T" && cat -e "$T"/transcript-*.txt
```

**What you should see:** the line under the field says
`appends to the existing file: PATH`. There is still one file. It holds
everything from before, then exactly one blank `$` line, then the new sentence.

**If you see something else:** two files means the name differed (check for a
typo); a lost earlier line means the file was overwritten, which is a bug.

**Result:**

### Step 10 of 10: Quit while recording (US1)

**Why this step:** quitting must wait for passages still being transcribed, so
the end of a meeting is not lost.

**Needs:** Step 9.

**Do:**

1. Press `r`, Backspace until empty, type `quit-test.txt`, press Enter.
2. Say a sentence and press `q` right as you finish speaking.
3. In the check terminal, run the command below.

**Run:**

```
cat -e "$T"/quit-test.txt
```

**What you should see:** the window shows `Finishing transcript…` briefly and
then closes. The file holds the last sentence. If it took longer than 10
seconds, the terminal instead prints
`corgi: N passages of PATH did not finish in time and are not in the transcript`.

**If you see something else:** the window closing at once with an empty file
means the quit did not wait for pending passages.

**Result:**

## Not covered here

- **`--ssh HOST`** (FR-024): needs a second machine with a running Corgi. The
  unit tests check that no transcript data reaches the bridge. To try it, run
  the same Step 4 with `--ssh HOST` and check that nothing was created under
  the host's `~/.local/share/corgi/transcripts`.
- **Default transcript folder and `voice.json` fallbacks** (FR-022):
  trying them means editing your real `voice.json`; the settings unit tests in
  Step 1 cover each field's fallback and notice.
- **Write failures** (`✗ recording stopped: REASON`): needs a full disk or a
  file removed under a running recording; covered by the recorder tests.
- **Dash-led contributions**: Whisper rarely transcribes a spoken dash, so the
  rule is covered by the turns tests only.

## Coverage

| Story | Covered by | Notes |
|---|---|---|
| US1 Record speech to a file | Steps 2, 4, 5, 9, 10 | Start, contributions, file mode, append, quit |
| US2 Record while muted | Step 6 | |
| US3 Pause and resume | Step 7 | Includes the resume break |
| US4 Reading view | Step 8 | Follow, scroll-back, colors |
| US5 Folder and timing | Steps 3, 4 | `--transcripts` only; settings fallbacks are in Step 1 |

## Results
