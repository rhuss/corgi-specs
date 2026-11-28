---
runbook_version: 1
feature: 011-tricks-title-item
status: drafted
mode: light
steps_total: 8
step_results: pending,pending,pending,pending,pending,pending,pending,pending
drafted_at: 2f0c206d
drafted_fingerprint: 3ed91e062066679a1c353d3109c29cb7624753fd4d965374a600267a78df3bc9
tested_at:
tested_fingerprint:
updated: 2026-11-22
---

# Try it: Trick title-row items

<!-- runbook-status -->
> **Status:** drafted · 0 of 8 steps · Mode: light · Drafted at 2f0c206d · 2026-11-22
<!-- /runbook-status -->

## What you're testing

A trick can now place one short item, optionally pressable, in the sidebar title row left of `[ + ]`. This journey runs the feature's unit tests, opens the isolated tricks sandbox, installs a tiny demo trick that draws a pressable dot, and then checks that the dot shows, toggles on click and from the keyboard, makes room by shortening the title (also with the machine selector shown), and disappears when the trick is disabled. It ends with a look at the documentation the trick was written from.

## Test environment

No fixtures. Everything runs in the worktree and in the `tricks` sandbox, which `./go.ts` builds and starts apart from your own Corgi.

## Steps

### Step 1 of 8: Run the feature's unit tests (US1, US2, US3)

**Why this step:** Confirms the contract, the daemon checks, the code-trick API and the sidebar layout pass on this machine before you look at anything by hand.

**Needs:** The worktree at `.claude/worktrees/011-tricks-title-item`.

**Run:**

```
cd /Users/rhuss/Development/context-engineering/corgi/.claude/worktrees/011-tricks-title-item && bun test src/tricks.test.ts src/trick_host.test.ts src/trick_runner.test.ts src/sidebar.test.ts src/render.test.ts src/controller.test.ts
```

**What you should see:** A summary line with `0 fail` and several hundred passing tests.

**If you see something else:** A failure in `src/sidebar.test.ts` points at the title-row layout; a timeout under heavy machine load can be retried with `--timeout 20000`.

**Result:**

### Step 2 of 8: Open the tricks sandbox (US1)

**Why this step:** The sandbox is a seeded Corgi world with fake agents and the bundled example tricks, separate from your own Corgi, so the demo trick cannot disturb real sessions.

**Needs:** Step 1.

**Run:**

```
cd /Users/rhuss/Development/context-engineering/corgi/.claude/worktrees/011-tricks-title-item && ./go.ts --sandbox tricks
```

**What you should see:** Corgi opens with three fake agents, the intro lists the tricks config folder, and the sidebar title row reads `workspaces` with `[ + ]` and `<` and no extra item.

**If you see something else:** A build error means the branch does not build; a different world means another sandbox name was used.

**Result:**

### Step 3 of 8: Install a demo title-item trick (US4)

**Why this step:** Writes a code trick exactly as `docs/tricks.md` describes: a dot that is red when on, faint when off, and toggles when pressed.

**Needs:** Step 2. Run this in a shell pane inside the sandbox, so `$HOME` is the sandbox's home.

**Run:**

```
D="${CORGI_TRICKS_DIR:-$HOME/.config/corgi/tricks}/title-demo" && mkdir -p "$D" && printf 'version = 1\nid = "title-demo"\nentry = "main.mjs"\n' > "$D/trick.toml" && cat > "$D/main.mjs" <<'EOF'
export async function register(on, corgi) {
  let lit = await corgi.get("lit", true);
  const draw = () =>
    corgi.draw("dot", {
      kind: "title",
      text: lit ? "●" : "○",
      color: lit ? corgi.palette.hot : corgi.palette.faint,
      press: async () => { lit = !lit; await corgi.set("lit", lit); draw(); },
    });
  draw();
}
EOF
corgi tricks reload && corgi tricks list
```

**What you should see:** `corgi tricks list` shows `title-demo` as running, next to the bundled examples.

**If you see something else:** `title-demo` listed with an error means the trick threw; the reason in the list (for example `TitleTooWide`) names the rule it broke.

**Result:**

### Step 4 of 8: See the item in the title row (US1)

**Why this step:** The core of the feature: a trick's status shows in a fixed spot without covering any pane.

**Needs:** Step 3.

**Do:**

1. Look at the sidebar's top row.

**What you should see:** A red `●` left of `[ + ]`, with one blank cell on each side of it; `[ + ]` and `<` sit exactly where they were in Step 2.

**If you see something else:** No dot means the viewer is not getting title views from its home daemon; a dot over `[ + ]` means the layout is wrong.

**Result:**

### Step 5 of 8: Toggle it with a click and with the keyboard (US2)

**Why this step:** Shows that a press reaches the trick and nothing else.

**Needs:** Step 4.

**Do:**

1. Click the `●`.
2. Press **prefix U** (`Ctrl+B U`), then Enter.
3. Click the blank cell between the dot and `[ + ]`.

**What you should see:** The click turns it into a faint `○`; **prefix U** focuses the dot first (reverse video) and Enter turns it back into a red `●`; clicking the blank cell does nothing, and no workspace dialog opens.

**If you see something else:** A click that opens the new-workspace dialog means the hit test falls through; focus landing on another trick button first means the focus order is wrong.

**Result:**

### Step 6 of 8: Make the row tight (US3)

**Why this step:** Corgi's own controls must stay usable: the title gives way first, then the item drops whole.

**Needs:** Step 5.

**Do:**

1. Drag the sidebar's right edge to the left, one column at a time, down to its narrowest.
2. Drag it back to the default width.

**What you should see:** The `workspaces` title shortens to `work…` first; after that the dot disappears whole (never half drawn); `[ + ]` and `<` stay usable at every width; at the default width the dot is back.

**If you see something else:** A dot drawn over the title or `[ + ]`, or a `[ + ]` that moves, is a layout bug.

**Result:**

### Step 7 of 8: Disable the trick (US1)

**Why this step:** Removing or disabling a trick must clear its item like its other drawings.

**Needs:** Step 6.

**Do:**

1. Open Settings → Tricks (`prefix i`), disable `title-demo`, close Settings.

**What you should see:** The dot disappears and the title row looks exactly as in Step 2.

**If you see something else:** A dot that stays means removal does not clear title items.

**Result:**

### Step 8 of 8: Check the docs match what you just used (US4)

**Why this step:** Trick authors should be able to write the Step 3 trick from the docs alone.

**Needs:** None.

**Run:**

```
cd /Users/rhuss/Development/context-engineering/corgi/.claude/worktrees/011-tricks-title-item && rg -n 'kind: "title"|TitleTooWide|TitleExists|title items' docs/tricks.md assets/corgi-tricks-skill.md
```

**What you should see:** Hits in both files: the `corgi.draw` title example, the raw `ui.set` example, the error names and the placement rules.

**If you see something else:** No hits in `assets/corgi-tricks-skill.md` means `corgi --skill tricks` does not mention the feature.

**Result:**

## Not covered here

- The machine selector case (two machines connected, title shortening beside `all ▾`) needs a second Corgi machine; the sidebar unit tests cover it, including the default width of 28.
- Pressing an item while a remote machine is shown, and items clearing while the home daemon is disconnected, need a remote daemon; `src/controller.test.ts` covers both.
- The raw JSONL path end to end is covered by the `tricks` integration suite (`bun build.ts --test && bun integration.ts tricks`), which needs the native test build.

## Coverage

- US1 (status glyph): Steps 1, 2, 4, 7.
- US2 (press): Steps 1, 5. The remote-machine press is only unit-tested (see above).
- US3 (tight row): Steps 1, 6. The scope-selector case is only unit-tested.
- US4 (same model as overlays, documented): Steps 3, 8.

## Results
