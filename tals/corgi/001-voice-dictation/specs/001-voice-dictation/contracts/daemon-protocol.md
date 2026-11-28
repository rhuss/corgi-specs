# Contract: Daemon protocol additions

- **Framing**: the existing framing, one JSON object per line.
- **Versioning**:
  - All ops below are versioned runtime ops: they carry `protocol: 3` through `envelope()` and appear in `hello.capabilities`.
  - The runtime protocol version is unchanged; the additions are new ops and one optional snapshot field.
  - The viewer protocol is unchanged.
- **Fixtures to update**: `src/fixtures/protocol.schema`, `src/fixtures/protocol-requests.json` (one sample per op, required by `protocol.test.ts`), and the pinned hash in `src/core_schema.test.ts`.
- **Error replies**: `{"ok":false,"err":"<Name>"}`. Names are added to `errors.ts` where needed.

## Ops used by voice mode

### `voice.watch` (stream)

Request:

```json
{ "op": "voice.watch", "protocol": 3, "pane": 12, "muted": false, "available": true }
```

- `pane` is optional: the voice process's own `CORGI_PANE`, sent only when it runs inside this runtime.

Reply: `{ "ok": true, "voice_id": "v-…", "muted": false, "viewer": true, "focus": "dictation" }`.

- `viewer` says whether any viewer is attached; `focus` is the title of the pane text would go to (the tab's title, else the pane's label, its agent, the program in front, or its folder), or null.
- The connection then stays open as a stream. The daemon pushes `{ "type": "voice.muted", "muted": true }` whenever mute changes from a viewer, and `{ "type": "voice.viewer", "viewer": true, "focus": "build" }` whenever either of those two changes (checked on its regular tick).
- Voice mode holds off while `viewer` is false: it records and transcribes nothing, so nothing fails with `NoViewer`. A daemon from before this field omits it; voice mode then assumes a viewer. (Added after the walkthrough.)
- **Errors**:
  - `VoiceAttached`: a presence already exists (FR-018).
  - `AlreadyAttached`: the connection is already in another stream mode.
- **Lifetime**: presence ends when this connection closes, or when no `voice.set` arrives for 3 s.

### `voice.set`

Request:

```json
{ "op": "voice.set", "protocol": 3, "voice_id": "v-…", "muted": true, "available": true }
```

- Renews the lease. `muted` and `available` are optional; omitting both is a pure heartbeat (sent every 1 s).
- Reply: `{ "ok": true, "muted": true }`. The reply carries the daemon's resulting state.
- **Errors**: `VoiceGone`, when the voice_id is unknown or expired. Voice mode reconnects.

### `voice.type`

Request:

```json
{ "op": "voice.type", "protocol": 3, "voice_id": "v-…", "text": "refactor the parser module" }
```

- Resolves the target ([data-model.md](../data-model.md#target-resolution-daemon-derived)).
- Writes `encodePaste(text, pane.bracketed_paste)` to the pane and runs the typed-input hooks.
- When the last input to that pane was also a `voice.type` (no keystroke, `pane.input`, `pane.keys` or `pane.send` since), a single space is typed before `text`, unless `text` already starts with whitespace. The daemon tracks this per pane (`Pane.dictated`), because only it knows which pane the text lands in.
- `text` is at most 4 KiB; already sanitized by voice mode, and encoded again here.
- Reply: `{ "ok": true, "pane": 7, "viewer": 2 }`.
- **Errors**: `NoViewer`, `NoFocusedPane`, `VoicePane`, `VoiceGone`, `InputBackpressure`.

### `voice.key` and `voice.attend` *(removed)*

These carried the spoken command words (submit, jump to attention). They were removed with User Story 3 after the walkthrough; voice mode only types text.

## Op used by viewers

### `voice.toggle`

Request: `{ "op": "voice.toggle", "protocol": 3 }`

- Flips `muted` unless the voice is unavailable; then it stays muted (FR-022).
- Pushes `voice.muted` to the watch stream and refreshes the snapshot.
- Reply: `{ "ok": true, "muted": true }`.
- **Errors**: `NoVoice`. The viewer shows the notice "Voice is not running" (US5.4).

## Snapshot field

```json
"voice": { "state": "listening" }
```

- Optional. Absent when there is no presence.
- `state` is `"listening"` or `"muted"`; `muted` covers `!available` (Q5).
- Read in `mirror.ts` with "absent means none", so older daemons work.
- Changes bump `runtime.refreshed()`, not `changed()`.

## Handoff

- Voice watch connections are closed when a live reload begins. Presence is not saved, so `persist/handoff.ts` `savedFields` and `src/fixtures/handoff.schema` stay unchanged.
- Voice mode sees EOF and reconnects (5 s retry).
