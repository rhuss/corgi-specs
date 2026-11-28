# Contract: `src/copy_cleanup.ts`

Pure functions, no I/O, no imports beyond `./text`.

- `mode(pref: CopyCleanup, gesture: "plain" | "modifier" | "mention"): Mode`
  Implements the table in data-model.md.
- `clean(snapshot: Snapshot, mode: Mode): Result`
  - `raw`: `text` is `lines.join("\n")` unchanged, `kind: "raw"`.
  - `dedent`: never flattens; one line is trimmed (FR-010), several lines get the shared indent removed (FR-008, FR-009, FR-011).
  - `clean`: classification per FR-001..FR-005, then flatten (FR-006, FR-007), dedent or trim.
- `wrap_margin: number`: the calibrated right margin (research R4).

Guarantees:
- Deterministic: the same snapshot and mode always give the same result.
- `clean` never returns more lines than the input and never reorders lines.
- A document result, re-indented by the removed prefix, equals the input's non-blank lines with trailing whitespace removed.
