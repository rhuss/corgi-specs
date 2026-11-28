---

description: "Task list for Voice Dictation"
---

# Tasks: Voice Dictation

**Input**: Design documents from `specs/001-voice-dictation/`

**Prerequisites**: [plan.md](plan.md), [spec.md](spec.md), [research.md](research.md), [data-model.md](data-model.md), [contracts/](contracts/), [quickstart.md](quickstart.md)

**Tests**: SC-008 explicitly requires automated tests for every behavior that does not need a real microphone or Whisper. Test tasks are therefore included. Within each story, write them first and see them fail.

**Organization**: tasks are grouped by user story, so each story can be built and checked on its own.

**Conventions every task follows (from AGENTS.md and HACKING.md)**:
- Tests sit beside the module (`foo.ts`, `foo.test.ts`, `bun:test`).
- Integration suites subclass `Runtime` (`tests/runtime.ts`) and are registered with `registerCase`. Wait with `until`/`settle`, never with bare sleeps (`tests/sleep_budget.test.ts`).
- Imports are namespaces named for their file. Closed name sets are string unions, parsed once at the boundary. Errors are compared by name through `src/errors.ts`.
- UI colors come from `src/palette.ts` tokens only.
- Run `bun format.ts` and `bun typecheck.ts` before marking a task done.
- [plan.md Global Constraints](plan.md#global-constraints) applies to every task.

## Interfaces

These are the shared names and signatures that tasks produce and consume. A task that implements one of them must use exactly these names. A task that consumes one may rely on it.

```ts
// src/voice/level.ts (T007)
export const default_threshold = 44;
export function rms(frame: Int16Array): number;
export function percentToRms(pct: number): number;
export function rmsToPercent(rms: number): number;            // clamped 0..100
export function step(threshold: number, dir: 1 | -1): number;  // ±2, clamped 0..100

// src/voice/wav.ts (T008)
export function encode(pcm: Int16Array, rate?: number): Uint8Array;

// src/voice/text.ts (T009)
export function clean(raw: string): string | null;

// src/voice/commands.ts (T010)
export type VoiceAction = "submit" | "attend";
export type CommandTable = ReadonlyMap<string, VoiceAction>;
export const defaults: Record<VoiceAction, string[]>;
export function build(overrides: Partial<Record<VoiceAction, string[]>>): CommandTable;
export function match(table: CommandTable, cleaned: string): VoiceAction | null;

// src/voice/settings.ts (T011)
export type VoiceSettings = { threshold: number; silence: number; model: models.ModelName; port: number;
  speech_filter: boolean; device: string | null; commands: Partial<Record<commands.VoiceAction, string[]>> };
export type VoiceFlags = Partial<Omit<VoiceSettings, "commands">>;
export function path(): string;
export function read(file: string): { settings: VoiceSettings; notices: string[] };
export function merge(settings: VoiceSettings, flags: VoiceFlags): VoiceSettings;

// src/voice/segmenter.ts (T012)
export type Segment = { pcm: Int16Array; started_at: number; duration: number };
export class Segmenter {
  constructor(opts: { threshold: number; silence: number; now: () => number });
  push(frame: Int16Array): Segment[];   // 20 ms frames in, finished segments out
  setThreshold(pct: number): void;
  abort(): void;                        // discard the segment in progress
  get recording(): boolean;
}

// src/voice/models.ts (T013)
export type ModelName = "tiny.en" | "base.en" | "small.en" | "medium" | "large-v3-turbo";
export type Entry = { name: ModelName | "filter"; file: string; url: string; bytes: number; sha256: string };
export const catalog: Record<ModelName, Entry>;
export const filter: Entry;
export function parseName(s: string): ModelName | null;
export function cacheDir(): string;
export function fileOf(entry: Entry): string;
export function installed(entry: Entry): boolean;

// src/voice/presence.ts (T015), daemon side
export type VoiceState = "listening" | "muted";
export class Presence {
  watch(client: unknown, req: { pane?: number; muted: boolean; available: boolean }, now: number): { voice_id: string; muted: boolean };
  set(req: { voice_id: string; muted?: boolean; available?: boolean }, now: number): { muted: boolean };
  toggle(): { muted: boolean };          // throws NoVoice
  expire(now: number): boolean;          // true when a presence was removed
  drop(client: unknown): boolean;
  target(viewers: readonly ViewerInfo[], panes: ReadonlySet<number>): { viewer: number; pane: number }; // NoViewer | NoFocusedPane | VoicePane
  projection(): { state: VoiceState } | undefined;
  onMuted: (muted: boolean) => void;     // set by server.ts to push voice.muted
}
type ViewerInfo = { viewer_id: number; active_seq: bigint | number; view_focus: number | null };

// src/voice/link.ts (T017); LocalLink here, SshLink in bridge.ts (T040)
export interface VoiceLink {
  watch(req: { pane?: number; muted: boolean; available: boolean }): Promise<{ voice_id: string; muted: boolean }>;
  set(state: { muted?: boolean; available?: boolean }): Promise<{ muted: boolean }>;
  type(text: string): Promise<{ pane: number; viewer: number }>;
  key(key: "submit"): Promise<{ pane: number; viewer: number }>;
  attend(): Promise<{ jumped: boolean }>;
  on(event: "muted", fn: (muted: boolean) => void): void;
  on(event: "closed", fn: (reason: string) => void): void;
  close(): void;
}

// src/voice/whisper.ts (T023)
export class Server {
  static start(opts: { binary: string; model: string; port: number; vadModel?: string;
    healthTimeoutMs?: number }): Promise<Server>;   // throws PortInUse
  transcribe(wav: Uint8Array, opts?: { timeoutMs?: number }): Promise<string>; // default 30000; throws Timeout
  on(event: "crashed", fn: (code: number | null) => void): void;
  stop(): Promise<void>;
}

// src/voice/capture.ts (T024, T054)
export type MicProblem = "mic_missing" | "mic_denied" | "mic_busy";
export type Device = { id: string; label: string; default: boolean };
export class Capture {
  static start(device: string | null, onFrame: (f: Int16Array) => void, onProblem: (p: MicProblem) => void): Capture;
  switch(device: string): void;
  stop(): void;
}
export function listDevices(): Promise<{ devices: Device[]; notice?: string }>;

// src/voice/session.ts (T025)
export type UtteranceStatus = "recording" | "transcribing" | "delivering" | "delivered" | "failed" | "discarded" | "dropped";
export type Utterance = { id: number; captured_at: number; duration: number; status: UtteranceStatus;
  text: string | null; kind: "text" | "command" | null; action: commands.VoiceAction | null; reason: string | null;
  timings: { transcribe_ms?: number; deliver_ms?: number } };
export class VoiceSession {
  constructor(deps: { link: () => Promise<VoiceLink>; transcriber: Pick<Server, "transcribe" | "on">;
    segmenter: Segmenter; commands: CommandTable; now: () => number; deliverTimeoutMs?: number /* 2000 */;
    retryMs?: number /* 5000 */ });
  frame(f: Int16Array): void;
  setMuted(muted: boolean): void;
  setAvailable(available: boolean, reason: MicProblem | "server_down" | null): void;
  readonly history: readonly Utterance[];
  readonly muted: boolean;
  readonly link_state: "connecting" | "connected" | "lost" | "refused" | "closed";
  on(event: "change", fn: () => void): void;
}

// src/attention.ts (T035)
export function pick(snapshot: mirror.Snapshot, workspace: number | null): { pane: number } | { headless: string } | null;
```

Error names, all declared in `src/errors.ts` by T001:
- `VoiceAttached`, `VoiceGone`, `NoVoice`, `NoViewer`, `NoFocusedPane`, `VoicePane`
- `PortInUse`, `DaemonLacksVoice`, `RemoteTooOld`, `RemoteMissing`, `ModelMissing`

Reuse existing names where present (`Timeout`, `TerminalRequired`, `FileNotFound`, `Usage`); T001 checks each one and adds only the missing ones.

The bridge's wire `reason` strings (`no_runtime`, `daemon_lacks_voice`, `bridge_version`, contracts/bridge-protocol.md) are mapped to these error names once, in `src/voice/bridge.ts`.

### Post-roll interfaces (2026-11-11, US7)

```ts
// segmenter.ts
type Timing = { silence; pre_roll; post_roll /* seconds, Infinity = whole pause */; min_speech; burst };
type Segment = { pcm; started_at; duration; post_roll /* effective s */; kept /* s */; dropped /* s */ };
// whisper.ts
Server.transcribe(wav, opts?: { timeoutMs?; pad? /* seconds */; segments? }): Promise<{ text: string; speech_end?: number }>;
// session.ts
transcriber.transcribe(wav, opts: { pad: number /* seconds */ }): Promise<{ text: string; speech_end?: number }>;
type Utterance = { /* ... */ cut?: { post_roll; kept; dropped }; speech_end?: number };
// settings.ts
type VoiceSettings = { /* ... */ post_roll: number /* "pause" in voice.json */ };
```

### Gauge interfaces (2026-11-11, US8)

```ts
// segmenter.ts
Segmenter.percent: number;        // threshold on the 0..100 scale, exactly as set
Segmenter.timing: Timing;         // seconds exactly as set
Segmenter.counts: boolean;        // recording with at least min_speech of speech
type Segment = { /* ... */ peak: number /* 0..100, 90th percentile over the frames up to the end of the last loud stretch */ };
// gauge.ts
type Outcome = "applied" | "applied_quiet_speech" | "no_speech_to_compare" | "too_loud" | "mic_failed";
choose(frames: Int16Array[], timing: Timing, old: number): { threshold: number; loudest: number; outcome: "applied" | "too_loud" };
warn(peaks: number[], threshold: number): "applied" | "applied_quiet_speech" | "no_speech_to_compare";
// session.ts
startGauge(): MicProblem | null;  // null when started
cancelGauge(): void;
gauge: { frames: Int16Array[]; loudest: number; progress: number } | null;
gauges: GaugeRow[];               // { at; old; threshold; loudest; outcome: Outcome; took_ms }
type Utterance = { /* ... */ peak?: number };
// corgi_animation.ts
gaugeScene(cells: number, progress: number, ms: number): { x: number; sprite: string };
writeGauge(width: number, ms: number, seed: number): string;   // one row
```
`main.ts` needs no change: the threshold lives in the segmenter, which the session already holds.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: can run in parallel (different files, no dependency on an unfinished task).
- **[Story]**: the user story the task belongs to (US1 to US8; US7 and US8 added 2026-11-11).

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: test fakes and module scaffolding that every later phase uses.

- [X] T001 Create the `src/voice/` directory and `tests/fixtures/voice/` directory, and add every error name listed under [Interfaces](#interfaces) to `src/errors.ts`, following how existing names are declared there. Reuse existing `Timeout`, `TerminalRequired`, `FileNotFound` and `Usage`, adding any that are missing
- [X] T002 [P] Write a PCM fixture generator in `tests/fixtures/voice/make_pcm.ts`. It writes raw s16le 16 kHz mono files: `speech.pcm` (1.5 s of a 300 Hz tone at RMS about 0.1, then 3 s of silence), `noise.pcm` (10 s at RMS about 0.003), `long.pcm` (35 s of continuous tone) and `two.pcm` (two speech bursts separated by 3 s of silence). Commit the generated files next to it
- [X] T003 [P] Write a fake `ffmpeg` executable (Bun script with a shebang) in `tests/fixtures/voice/ffmpeg`. Behavior:
  - With `-list_devices true`, print avfoundation-style device lines to stderr and exit 1.
  - Otherwise, stream the file named by `CORGI_FAKE_PCM` to stdout at real-time pace in 20 ms chunks, then idle until killed.
  - Honor `CORGI_FAKE_FFMPEG_FAIL=denied|busy|missing` by printing a matching stderr message and exiting 1.
  - Record its argv to `CORGI_FAKE_FFMPEG_LOG`.
- [X] T004 [P] Write a fake `whisper-server` executable in `tests/fixtures/voice/whisper-server`. It parses `--port` and `--vad`, serves `GET /health` → `{"status":"ok"}` and `POST /inference` → `{"text":" <next line of CORGI_FAKE_WHISPER_SCRIPT>\n"}`, and prints `--vad` in `--help` output. `CORGI_FAKE_WHISPER_MODE=crash_after:N|hang|slow:MS` makes it exit after N requests, never answer, or delay replies. It records requests to `CORGI_FAKE_WHISPER_LOG`
- [X] T005 [P] Write a fake `ssh` executable in `tests/fixtures/voice/ssh`. It drops ssh options (`-T`, `-o X`) and the host, then runs the remaining remote command with `sh -c`. `CORGI_FAKE_SSH_DROP_AFTER=MS` kills the child and exits 255 after MS milliseconds, to simulate a network drop
- [X] T006 Add a helper `voiceEnv(t: Runtime)` in `tests/voice_support.ts`. It prepends `tests/fixtures/voice/` to `PATH` and sets `XDG_CACHE_HOME`/`XDG_STATE_HOME` inside the test temp dir. It writes a fake model file of the catalog size for `base.en` and the filter, with `CORGI_VOICE_SKIP_VERIFY=1` honored only in test builds (see T013). It also sets `CORGI_VOICE_SSH` to the fake ssh

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: pure voice-side modules, the daemon presence core and the protocol additions that all stories build on.

**⚠️ CRITICAL**: no user story work can begin until this phase is complete.

### Pure voice-side modules

- [X] T007 [P] Implement `src/voice/level.ts`:
  - `rms(frame: Int16Array): number` (samples / 32768).
  - `percentToRms(pct)` = `exp(ln 0.001 + pct/100 * ln 500)` and `rmsToPercent(rms)` = `(ln(rms) - ln 0.001) / ln 500 * 100`, clamped to 0..100.
  - `default_threshold = 44`.
  - `step(threshold, dir)`: moves by 2, clamped to 0..100.

  Unit tests in `src/voice/level.test.ts`: round trip, 44 ≈ RMS 0.015, clamping at both ends.
- [X] T008 [P] Implement `src/voice/wav.ts` `encode(pcm: Int16Array, rate = 16000): Uint8Array` (a 44-byte RIFF header, mono s16le), with a unit test in `src/voice/wav.test.ts` checking the header fields and data length
- [X] T009 [P] Implement `src/voice/text.ts` `clean(raw: string): string | null`, applied in this order (research.md R6):
  1. Remove ESC/CSI/OSC sequences and all C0/C1 control characters (FR-007). Collapse whitespace and trim.
  2. Return null when the whole text is wrapped in `[]`, `()` or `**`, or contains ♪/♫ (FR-006, `[BLANK_AUDIO]`).
  3. Return null when the lowercase, punctuation-free text equals one of: "thank you", "thanks for watching", "thank you for watching", "you", "bye", "subtitles by the amara org community".
  4. Remove standalone filler words `um`, `uh`, `hmm`, `ah`, `er` (case-insensitive, whole words, together with an adjacent comma), and re-trim.
  5. Return null when empty.

  No separator is added (clarification Q1). Unit tests in `src/voice/text.test.ts`: "um, uh, let's add tests" → "let's add tests"; "[BLANK_AUDIO]" → null; "\x1b[31mred\x1b[0m" → "red"; "thank you for the fix" is kept; a lone "Thank you." → null.
- [X] T010 [P] Implement `src/voice/commands.ts`:
  - `type VoiceAction = "submit" | "attend"`.
  - `defaults = { submit: ["send"], attend: ["next"] }`.
  - `build(overrides)` returns a word → action lookup table. A configured list replaces that action's defaults, and unconfigured actions keep theirs (FR-012). It throws `Usage` when one word maps to two actions.
  - `match(table, cleanedText): VoiceAction | null`: lowercase, strip trailing `.,!?;:`, compare the whole remainder (FR-010).

  Unit tests in `src/voice/commands.test.ts`: "Send." → submit; "the next step is to refactor" → null; the `submit: ["send","done"]` override keeps `next` (US3.5).
- [X] T011 [P] Implement `src/voice/settings.ts`.
  - **Read**: `read(file)` reads `${XDG_STATE_HOME:-$HOME/.local/state}/corgi/voice.json` and returns `{ settings, notices }`, validating each field leniently (contracts/settings.md):
    - `threshold` integer 0..100, default 44
    - `silence` number 0.5..10, default 2.5
    - `model` one of `tiny.en|base.en|small.en|medium|large-v3-turbo`, default `base.en`
    - `port` integer 1024..65535, default 8234
    - `speech_filter` boolean, default true
    - `device` non-empty string or null, default null
    - `commands` `{ submit?: string[], attend?: string[] }`, each word non-empty after normalization
  - **Fallback**: an invalid field uses its default and adds one notice in the form `voice.json: "threshold" must be 0..100; using 44`. Invalid JSON, a non-object or a file over 64 KiB gives the defaults plus one notice.
  - **Flags**: `merge(settings, flags)` applies `--model`, `--threshold`, `--silence`, `--port`, `--device`, `--no-filter` (FR-030).

  Unit tests in `src/voice/settings.test.ts`.
- [X] T012 Implement `src/voice/segmenter.ts`, a pure `Segmenter` fed 20 ms frames with an injected clock (depends on T007):
  - Speech means frame RMS ≥ `percentToRms(threshold)`.
  - 0.3 s pre-roll.
  - The utterance ends after `silence` seconds below the threshold, with trailing silence trimmed to 0.3 s.
    *(2026-11-11: the fixed 0.3 s trim is superseded by the configurable post-roll, T062 to T063.)*
  - Hard cap at 30 s: emit the segment and continue straight into a new one (US1.5).
  - Drop segments with less than 0.2 s of speech frames.
  - `setThreshold()` applies live.
  - `abort()` discards the current segment (used by mute, Q2).

  Unit tests in `src/voice/segmenter.test.ts` using the `tests/fixtures/voice/*.pcm` shapes generated in memory (speech → one segment; noise → none; long → a 30 s segment plus a remainder; two → two segments).
- [X] T013 [P] Implement `src/voice/models.ts`:
  - `type ModelName` and the catalog `{ name, file, url, bytes, sha256 }` for `tiny.en`, `base.en`, `small.en`, `medium`, `large-v3-turbo`, plus `filter` (`ggml-silero-v6.2.0.bin`), with the URLs and byte sizes from research.md R5.
  - Fill each `sha256` once from `https://huggingface.co/api/models/ggerganov/whisper.cpp/tree/main` and `https://huggingface.co/api/models/ggml-org/whisper-vad/tree/main` (field `lfs.oid`) and hard-code it.
  - `cacheDir()` = `${XDG_CACHE_HOME:-$HOME/.cache}/corgi/voice`.
  - `installed(entry)` means the file exists with exactly `bytes`.
  - `parseName(s): ModelName | null`.

  Unit tests in `src/voice/models.test.ts`.

### Daemon presence and protocol

- [X] T014 Add the voice ops to `src/protocol.ts` as versioned runtime ops: `voice.watch`, `voice.set`, `voice.type`, `voice.key` (`key: "submit"`), `voice.attend`, `voice.toggle`, with request and reply shapes exactly as in contracts/daemon-protocol.md (`voice.type` `text` at most 4 KiB). Also add the optional snapshot field `voice?: { state: "listening" | "muted" }`. Then update the fixtures:
  - `src/fixtures/protocol.schema`
  - one sample per op in `src/fixtures/protocol-requests.json`
  - the pinned hash in `src/core_schema.test.ts`

  Use e07c9cb (`smart_links.configure`) as the pattern.
- [X] T015 Implement the daemon side in `src/voice/presence.ts`:
  - **State**: at most one `VoicePresence { voice_id, client, muted, available, pane, lease_until }`.
  - **Methods**:
    - `watch(client, req)`: create the presence, or throw `VoiceAttached` (FR-018).
    - `set(req, now)`: renew the lease to `now + 3 s`, apply `muted`/`available`, throw `VoiceGone` for an unknown id.
    - `expire(now)`
    - `drop(client)`
    - `toggle()`: throw `NoVoice` when there is no presence; flip `muted` unless `!available`, which leaves it muted (FR-022, Q5).
    - `target(viewers, panes)`: the live viewer with max `active_seq`, then its `view_focus`. Throw `NoViewer`, `NoFocusedPane` or `VoicePane`.
    - `projection()`: `{state}` or undefined, with `muted` when `muted || !available`.

  Unit tests in `src/voice/presence.test.ts`: targeting with 2 viewers and different `active_seq`, the VoicePane case, lease expiry, toggle while unavailable.
- [X] T016 Wire presence into the daemon (depends on T014, T015):
  - **`src/server.ts`**:
    - Route `voice.watch` as a stream mode on the connection (reject `AlreadyAttached` like `session.subscribe`). Push `{type:"voice.muted",muted}` on changes.
    - Call `presence.drop` from the client disconnect callback.
    - Run `presence.expire` on a 1 s timer (warn once per distinct failure).
    - Close voice watch connections before a live handoff, so `persist/handoff.ts` `savedFields` and `src/fixtures/handoff.schema` stay unchanged.
    - Route `voice.set` and `voice.toggle`.
  - **`src/session.ts`**: add `voice` from `presence.projection()` to the snapshot. Bump with `runtime.refreshed()` on every presence change, never `changed()`.
  - **`src/mirror.ts`**: read `snapshot.voice`, treating absent as none (older daemons).
- [X] T017 Implement `src/voice/link.ts`:
  - **Interface**: the `VoiceLink` interface (`watch`, `set`, `type`, `key`, `attend`, events `muted` and `closed`).
  - **`LocalLink`**: connects to the resolved socket (`src/os.ts` path logic), sends `hello`, and throws `DaemonLacksVoice` when `hello.capabilities` lacks `voice.watch`.
    - Keeps one watch connection and sends `voice.set` heartbeats every 1 s.
    - Runs every other request on its own fresh connection with a 2 s deadline. On timeout it destroys that connection and rejects with `Timeout` (FR-013, research.md R9).

  Unit tests in `src/voice/link.test.ts` against a stub Unix-socket server: a hung request does not delay the next one; heartbeat cadence.

### Foundational integration

- [X] T018 Write the integration suite `tests/voice.test.ts` (`registerCase("Voice", …)`) with a fake voice client built on `LocalLink`, covering the presence basics:
  - a second `voice.watch` → `VoiceAttached`;
  - presence appears in the viewer snapshot (`a.state.data`) and disappears within 5 s after the client closes, and after heartbeats stop without closing (FR-022);
  - `hello.capabilities` lists the voice ops.

**Checkpoint**: the daemon has presence, targeting and the snapshot field. The pure modules are tested.

---

## Phase 3: User Story 1 - Dictate into the focused pane (Priority: P1) 🎯 MVP

**Goal**: speech in, cleaned text typed (not submitted) into the focused pane of the last-active viewer, locally.

**Independent Test**: with the fakes, run `corgi voice` against a test runtime and confirm the scripted text appears in the focused pane without Enter, then moves with the focus (US1.1 to US1.5). Manual: quickstart.md section 3, first rows.

### Tests for User Story 1 ⚠️

- [X] T019 [P] [US1] Extend `tests/voice.test.ts` with `voice.type` cases:
  - text lands in the focused pane of the viewer with the highest `active_seq` when two viewers are attached (FR-009);
  - focus switch retargets (US1.4);
  - no viewer → `NoViewer`;
  - closed focused pane → `NoFocusedPane`;
  - a registered voice pane focused → `VoicePane`;
  - text containing `\x1b[201~` and `\r` reaches the pane without ending the paste or submitting (FR-007);
  - with bracketed paste on, the text is wrapped in paste markers.
- [X] T020 [US1] Add an end-to-end case in `tests/voice.test.ts` that runs `dist/corgi-test voice` under the `Pty` class with `voiceEnv`:
  - `CORGI_FAKE_PCM=two.pcm` and `CORGI_FAKE_WHISPER_SCRIPT` lines `"refactor the parser module"` and `"[BLANK_AUDIO]"` → only the first text is typed, with no Enter; the history shows "delivered".
  - `noise.pcm` → nothing typed (US1.3).
  - `CORGI_FAKE_WHISPER_MODE=crash_after:1` → the next utterance fails, the UI says to restart voice mode, and the presence projection is `muted` (Q3, Q5).
  - A missing model file → exit 1 before listening, with the setup command naming the model (FR-029).
- [X] T021 [P] [US1] Write a unit test `src/voice/session.test.ts` for the pipeline with injected fakes (capture source, transcriber, link, clock):
  - deliveries are serialized;
  - a delivery that never resolves is marked failed after 2 s, and the next utterance is delivered within its normal latency (SC-007);
  - utterances finished while the link is lost are marked failed "not connected" and never sent later (FR-016).

### Implementation for User Story 1

- [X] T022 [US1] Add the `voice.type` handler to `src/server.ts`:
  1. Resolve the target through `presence.target`.
  2. Write `viewerNative.encodePaste(text, pane.terminal.bracketed_paste ?? false)` with `pane.terminal.send`.
  3. Run the same typed-input side effects `pane.input` runs (`p.typed()`, `detection.observeInput`).
  4. Reply `{ok, pane, viewer}`.

  Reject text over 4 KiB with `Usage`.
- [X] T023 [P] [US1] Implement `src/voice/whisper.ts`.
  - **`Server.start({ binary, model, port, vadModel? })`**:
    - Probe `127.0.0.1:port` first and throw `PortInUse` when anything answers.
    - Spawn `whisper-server -m <model> --host 127.0.0.1 --port <port> [--vad --vad-model <file>]`.
    - Poll `GET /health` every 250 ms up to 60 s.
    - Emit `crashed` on an unexpected exit.
  - **`stop()`**: SIGTERM, then SIGKILL after 3 s.
  - **`transcribe(wav)`**: `POST /inference` multipart with `file`, `temperature=0.0`, `beam_size=1`, `no_speech_thold=0.6`, `entropy_thold=2.4`, `logprob_thold=-1.0` and `response_format=json`, with a 30 s timeout; returns the trimmed `.text`.

  Unit tests in `src/voice/whisper.test.ts` using the fake server from T004:
  - **Port in use**: with a `Bun.serve` already listening on the port, `Server.start` rejects with `PortInUse` and spawns nothing; the message names the port and `--port` (edge case).
  - **Hung transcription**: with `CORGI_FAKE_WHISPER_MODE=hang` and `transcribe(wav, { timeoutMs: 200 })`, it rejects with `Timeout` after about 200 ms.
  - **Crash**: with `crash_after:1`, the second request rejects and `crashed` fires once.
  - **Health timeout**: with `healthTimeoutMs: 300` and a server that never answers `/health`, start rejects and the child is killed.
- [X] T024 [P] [US1] Implement `src/voice/capture.ts`:
  - **`start(device)`**: spawn `ffmpeg -hide_banner -loglevel error`, followed by:
    - macOS: `-f avfoundation -i ":<device|default>"`
    - Linux: `-f pulse -i <device|default>`
    - then `-f s16le -ac 1 -ar 16000 -`
  - **Frames**: yield 20 ms `Int16Array` frames from stdout.
  - **Errors**: classify stderr and exit into `mic_missing | mic_denied | mic_busy`, and map ENOENT to `FileNotFound` through `src/subprocess.ts`.
  - **`stop()`**

  Unit tests in `src/voice/capture.test.ts` using the fake ffmpeg from T003.
- [X] T025 [US1] Implement `src/voice/session.ts` (`VoiceSession`, depends on T010, T012, T017, T023, T024). It wires capture frames into the segmenter, segments through `wav.encode` into a transcription queue, and results through `text.clean` and `commands.match` (text only in US1) into a serial delivery queue with a 2 s bound.
  - **History**: maintain `Utterance` entries with `status: "recording" | "transcribing" | "delivering" | "delivered" | "failed" | "discarded" | "dropped"` and `reason` (data-model.md).
  - **Reconnect**: on link loss, retry every 5 s and mark utterances "not connected" in the meantime.
  - **Server crash**: on a crash, mark the in-flight utterance failed "server crashed", stop listening, set `available=false` through `voice.set`, and never restart the server (FR-003).
- [X] T026 [US1] Implement the base voice UI in `src/voice/ui.ts`, modeled on `inTerminal` in `src/signin.ts`:
  - alternate screen, raw mode, SGR mouse;
  - the native `Differ` from `src/frame_diff.ts` at 20 Hz;
  - terminal restore on exit, SIGHUP and SIGTERM.

  Layout:
  - a header with the target (`local` or the host), the device label and the mode;
  - a 20-cell level meter with a threshold marker and a `T:NN` label;
  - a history list, newest at the bottom, showing in progress, delivered, failed with reason, or discarded (muted), with `dropped` hidden;
  - a footer with key hints;
  - startup notices (settings notices, the filter reminder).

  `q`/Ctrl+C quits. Palette tokens only. Unit render tests in `src/voice/ui.test.ts`, writing into a `Writer` like `src/sidebar.test.ts`.
- [X] T027 [US1] Implement `src/voice/main.ts`, and wire `voice` in the `src/main.ts` switch as a lazy `await import`.
  - **Guard**: throw `TerminalRequired` when stdin or stdout is not a TTY. No `NestedCorgi` check.
  - **Startup order**, as in contracts/cli.md:
    1. read and merge settings;
    2. check the model is installed, else throw `ModelMissing` and exit 1 with `corgi voice setup --model <name>`;
    3. find `whisper-server`;
    4. connect `LocalLink` with `pane` = `CORGI_PANE` when `CORGI_SOCKET` matches the target;
    5. start the server, with `--vad` only when the filter is installed and enabled (the reminder otherwise, FR-029);
    6. start capture;
    7. run the UI.
  - **Exit cleanup**: on exit, stop capture and the server and close the link (FR-027).
  - **Errors**: map the startup errors to the one-line messages in contracts/cli.md through the `src/main.ts` error formatter.
- [X] T028 [US1] Add `--verbose` to `src/voice/main.ts`, configuring `src/log.ts` to append to `${XDG_STATE_HOME:-$HOME/.local/state}/corgi/voice.log`. Log one line per utterance (segment duration, transcribe_ms, deliver_ms, outcome, reason, dropped-reason) and server health and stderr tail, and nothing to the UI (FR-031)

**Checkpoint**: local dictation works end to end with the fakes and with a real microphone (quickstart section 3, first three rows).

---

## Phase 4: User Story 2 - Set up voice in one step (Priority: P1)

**Goal**: `corgi voice setup` checks the dependencies, downloads the models with progress and verification, and reports readiness.

**Independent Test**: in a fresh `XDG_CACHE_HOME`, run setup against a local HTTP stub serving model files and check the downloads, the skip on rerun, an unknown model, and a missing `whisper-server` (US2.1 to US2.6).

### Tests for User Story 2 ⚠️

- [X] T029 [P] [US2] Write unit tests in `src/voice/setup.test.ts` with a local `Bun.serve` stub serving small fake model files, using a test-only catalog override for URL, bytes and sha256:
  - downloads go to `.part` and are renamed after the size and SHA-256 check;
  - a checksum mismatch deletes `.part` and fails;
  - a rerun downloads nothing (US2.2);
  - `--model tiny.en` fetches only that model (US2.4);
  - an unknown model → `Usage` listing the names (US2.5);
  - a missing `whisper-server` or `ffmpeg` → a report line with the platform install hint and exit 1 (US2.3);
  - a `whisper-server --help` without `--vad` → reported as too old.

### Implementation for User Story 2

- [X] T030 [US2] Implement `src/voice/setup.ts` `run({ model })`.
  - **Dependency checks**: locate `whisper-server` (and check that `--help` mentions `--vad`) and `ffmpeg` with `src/discovery.ts` `onPath`. Print `[ok] path` or `[missing]` with a hint:
    - macOS `brew install whisper-cpp` / `brew install ffmpeg`
    - Arch `pacman -S whisper-cpp`
    - Debian `apt install whisper.cpp-tools`
    - otherwise build whisper.cpp from source
  - **Downloads**: download the selected model and the filter when not installed, showing one updating progress line (bytes and percent), verified per T013.
  - **Result**: print a final ready or not-ready line. Exit 0 when ready, 1 otherwise.
- [X] T031 [US2] Wire `corgi voice setup [--model NAME]` in `src/voice/main.ts` and `src/main.ts`, and add `corgi voice` and `corgi voice setup` lines to `assets/help.txt`. Check that `tests/cli.test.ts` help assertions still pass
- [X] T032 [US2] Make the voice-mode startup reminder in `src/voice/main.ts` name `corgi voice setup` when the filter file is missing, and continue without `--vad` (US2.6). Cover this in the end-to-end case of `tests/voice.test.ts` by deleting the fake filter file

**Checkpoint**: a new user can go from nothing to ready with one command.

---

## Phase 5: User Story 3 - Submit and navigate by voice (Priority: P2)

**Goal**: whole-utterance command words "send" (submit) and "next" (Jump to attention), configurable per action.

**Independent Test**: with the fakes, script "send" and "next" utterances. Confirm Enter is sent through the pane's keyboard encoder, the viewer focuses the attention target, and sentences containing the words are typed as text (US3.1 to US3.6).

### Tests for User Story 3 ⚠️

- [X] T033 [P] [US3] Extend `tests/voice.test.ts`:
  - `voice.key submit` sends the pane-encoded Enter (the kitty and legacy modes, like the 2ff6e18 tests);
  - `voice.attend` with one agent needing input in another tab → that viewer focuses it, with `jumped: true` (US3.2);
  - with none waiting → `jumped: false` and the history reason "nothing needs attention" (US3.6);
  - the end-to-end script `"um, send"` → submit fires and no "send" is typed (US3.4);
  - `"the next step is to refactor"` → typed (US3.3);
  - a `voice.json` with `commands.submit: ["send","done"]` → "done" submits and "next" still attends (US3.5).
- [X] T034 [P] [US3] Add unit tests in `src/attention.test.ts` for the extracted attention-target selection, matching current `controller.attention()` behavior: the oldest `needs_input`, then `finished`, then a headless session

### Implementation for User Story 3

- [X] T035 [US3] Extract the target selection from `Controller.attention()` (`src/controller.ts`, around the `attention()` method) into a pure `src/attention.ts` `pick(snapshot, …)`, and make the controller call it with unchanged behavior. Keep `src/attention.ts` free of Node and native imports
- [X] T036 [US3] Add handlers to `src/server.ts`:
  - `voice.key` (`key: "submit"` only, parsed to the union): resolve the target and send `viewerNative.encodeKey(pane.terminal.handle, logicalKey("enter"))`.
  - `voice.attend`: resolve the target viewer (`NoViewer`), run `attention.pick` on the daemon's snapshot, queue the existing `action` control `{name:"attention"}` for that viewer when a target exists, and reply `{jumped}`.
- [X] T037 [US3] In `src/voice/session.ts`, route results that `commands.match` classifies as commands to `link.key("submit")` or `link.attend()` instead of `link.type`, with the same 2 s bound. Record `kind: "command"` and `action`, and the reason "nothing needs attention" when `jumped` is false. Build the command table from `settings.commands` at start

**Checkpoint**: hands-free submit and navigation work locally.

---

## Phase 6: User Story 4 - Dictate into a remote Corgi (Priority: P2)

**Goal**: `corgi voice --ssh HOST` with identical behavior; only JSON lines cross SSH.

**Independent Test**: `tests/voice_bridge.test.ts` runs voice mode with `--ssh fakehost` through the fake ssh against a test runtime and repeats the US1 and US3 delivery checks, plus the drop, reconnect and old-version cases (US4.1 to US4.4).

### Tests for User Story 4 ⚠️

- [X] T038 [P] [US4] Write the integration suite `tests/voice_bridge.test.ts` (`registerCase("VoiceBridge", …)`) using `voiceEnv`:
  - **Handshake**: the bridge sends `ready` with `bridge: 1`, and `voice.type` through it lands in the focused pane (US4.1).
  - **Drop**: `CORGI_FAKE_SSH_DROP_AFTER` → the history shows "failed: not connected" for an utterance during the drop, the link reconnects within about 5 s, and nothing is typed late (US4.2, FR-016).
  - **Ping loss**: when pings stop, the bridge exits within 3 s and the runtime drops the presence within 5 s.
  - **Old remote**: a fake remote `corgi` that exits 2 with `corgi: unknown command` → the message "Corgi on fakehost has no voice support" and no dictation (US4.3, FR-017).
  - **No audio**: a recorded bridge stdin/stdout transcript contains only JSON lines with the ops in contracts/bridge-protocol.md (US4.4).
  - **Settings**: a remote `voice.json` is ignored (Q4).
  - **Mute across reconnect**: mute from the voice side, drop the link with `CORGI_FAKE_SSH_DROP_AFTER`, and let it reconnect. The runtime snapshot shows `muted` again after the reconnect, and no utterance is delivered while muted.

### Implementation for User Story 4

- [X] T039 [US4] Implement the remote side `corgi __voice-bridge` in `src/voice/bridge.ts`, and register it in `src/main.ts` (with no help entry):
  - Resolve the default socket and connect through `LocalLink`. Write exactly one `ready` or `refused` line (`no_runtime`, `daemon_lacks_voice`, `bridge_version`).
  - Relay the `{id, op, …}` requests to `LocalLink`, adding `protocol` and `voice_id`. Answer `ping` with `pong` and forward `voice.muted` events.
  - Exit when stdin closes or 3 s pass without a ping.
  - Never read `voice.json`, and never write anything to stdout except protocol lines.
- [X] T040 [US4] Implement the local side `SshLink` in `src/voice/bridge.ts`, implementing `VoiceLink`:
  - **Spawn**: `${CORGI_VOICE_SSH:-ssh} -T -o ServerAliveInterval=2 -o ServerAliveCountMax=2 [-o BatchMode=yes on reconnects] HOST "sh -c 'exec \"\$(command -v corgi || echo \$HOME/.local/bin/corgi)\" __voice-bridge'"`.
  - **Liveness**: ping every 1 s and treat 3 s without `pong`, or EOF, as lost.
  - **Exit before `ready`**: map it to `RemoteTooOld` (status 2 plus "unknown command"), `RemoteMissing` (127 or "not found") or an ssh error carrying stderr. Map `refused` reasons to `DaemonLacksVoice` (`daemon_lacks_voice`), `VoiceAttached` and the no-runtime message.
  - **Per request**: apply the 2 s bound to each request.
- [X] T041 [US4] Add `--ssh HOST` to `src/voice/main.ts`. Make the first connection before entering the full-screen UI, so ssh prompts work in the normal terminal. Show `HOST` as the target in the UI header, and never pass a `pane` for remote targets

**Checkpoint**: remote dictation behaves like local.

---

## Phase 7: User Story 5 - Mute from either side (Priority: P2)

**Goal**: one mute state shared by the voice UI and Corgi, with a `prefix M` shortcut, a clickable sidebar indicator, and an indicator that reflects absence and unavailability.

**Independent Test**: with a fake voice client, toggle from the viewer (`voice-mute`), the voice side (`voice.set`) and an indicator click. Check that both sides agree within 1 s, that nothing is transcribed while muted, and that the indicator disappears after the client ends (US5.1 to US5.7).

### Tests for User Story 5 ⚠️

- [X] T042 [P] [US5] Extend `tests/voice.test.ts` with mute sync:
  - viewer `action voice-mute` → the voice client receives `voice.muted` within 1 s, and the snapshot shows `muted` (US5.1, SC-006);
  - `voice.set {muted:false}` → the viewer state shows `listening` (US5.2);
  - an SGR click on the indicator cell toggles (US5.6);
  - `voice-mute` with no voice → the notice "Voice is not running" and no error (US5.4);
  - `available:false` → the indicator shows muted and a toggle keeps it muted (FR-022).
  - **Microphone failure, end to end**: run `dist/corgi-test voice` under `Pty` with `CORGI_FAKE_FFMPEG_FAIL` set to each of `denied`, `busy` and `missing`. For each:
    - voice mode stays running;
    - the UI shows the matching problem text, and for `denied` the macOS Privacy and Security, Microphone fix;
    - the snapshot `voice.state` is `muted`;
    - `voice-mute` from the viewer leaves it `muted`;
    - nothing is typed into the focused pane.
- [X] T043 [P] [US5] Add unit tests:
  - `src/bindings.test.ts`: `voice-mute` is bound to `prefix M` in corgi, tmux, herdr and cmux, and `mute` is still `prefix m` (FR-023).
  - `src/sidebar.test.ts`: `● mic` in `accent` bold when listening, `○ mic` in `muted` when muted, nothing when absent or collapsed, other title-row items at unchanged columns, `View.hit` returns `voice` on the indicator cells.
  - `src/voice/session.test.ts`: muting during `recording` or `transcribing` marks the utterance "discarded (muted)" and delivers nothing (Q2, FR-021), and frames while muted never reach the transcriber.

### Implementation for User Story 5

- [X] T044 [US5] Add the `voice.toggle` handler to `src/server.ts` through `presence.toggle()`, pushing `voice.muted` to the watch stream and calling `runtime.refreshed()`
- [X] T045 [P] [US5] Add the action `voice-mute: "void"` with the title "Mute / unmute voice" to `src/action.ts`. Add a `case` in `Controller.perform` (`src/controller.ts`, next to the `mute` case) that sends `voice.toggle`; on `NoVoice` it shows the notice "Voice is not running"
- [X] T046 [P] [US5] Bind `{ key: 77 /* M */, prefixed: true, action: { name: "voice-mute" } }` in `corgiPrefix` (covers corgi and cmux), in the tmux table and in the herdr table in `src/bindings.ts`, next to each `prefix m` entry
- [X] T047 [US5] Draw the indicator in `src/sidebar.ts`:
  - **State**: a `voice: "listening" | "muted" | null` field on `View`.
  - **Drawing**: draw `● mic` (`accent`, bold) or `○ mic` (`muted`) in the title row immediately left of `[ + ]`. Skip it when the width cannot keep "workspaces", `[ + ]` and `<` intact, and when collapsed.
  - **Hit testing**: add `Hit` tag `voice` to the union and `View.hit`.
  - **Imports**: no new Node or native imports (the `site/` constraint).
- [X] T048 [US5] Plumb the indicator state and clicks:
  - Add `voice` to the `Ui` type in `src/render.ts` (default null) and copy it onto the sidebar view like `corgi_badge`.
  - Show the hand pointer for `Hit` `voice`.
  - Fill it in `src/controller.ts` from the mirror's snapshot `voice` field.
  - In the sidebar mouse branch of `src/controller.ts`, map `case "voice"` to `perform({ name: "voice-mute" })`.
- [X] T049 [US5] In `src/voice/session.ts` and `src/voice/ui.ts`:
  - **Mute key**: `m` toggles mute through `link.set({muted})`.
  - **Mute effect**: on mute, from either side, call `segmenter.abort()`, drop any pending transcription result, and mark it "discarded (muted)". Skip transcription entirely while muted.
  - **Pushed state**: apply pushed `voice.muted` events.
  - **Availability**: on microphone failure, set `available:false`, show the reason and fix (macOS: System Settings, Privacy and Security, Microphone, for `TERM_PROGRAM`), and set `available:true` again when capture recovers.
  - **Reconnect**: send the current state on reconnect.
- [X] T050 [P] [US5] Add a row "Mute / unmute voice" bound to `voice-mute` after the "Mute / unmute" row in the AGENTS → Manage group of `src/shortcut_help.ts`, and confirm in `src/shortcut_help.test.ts` that the overlay still fits 112×36

**Checkpoint**: mute is shared both ways, and the indicator is accurate.

---

## Phase 8: User Story 6 - Tune the microphone and see what happened (Priority: P3)

**Goal**: threshold keys and wheel, a device picker with a live switch, a scrollable history, and a clean `q` exit.

**Independent Test**: in the voice UI under `Pty` with the fakes, press `+`/`-`, send SGR wheel events over the meter row, open the picker and select a second fake device, page the history and quit. Check the threshold values, the new ffmpeg argv, the scroll offset, and the cleanup (US6.1 to US6.6).

### Tests for User Story 6 ⚠️

- [X] T051 [P] [US6] Add unit tests in `src/voice/ui.test.ts`:
  - `+`/`-` change the threshold by 2, clamped to 0..100 (US6.1);
  - wheel up and down on the meter row change it one step per notch, and wheel elsewhere does nothing (US6.2);
  - PgUp/PgDn scroll the history (US6.5);
  - the picker renders the devices with the default marked.
- [X] T052 [P] [US6] Extend the end-to-end case in `tests/voice.test.ts`:
  - picker selection restarts the fake ffmpeg with the new device id (checked through `CORGI_FAKE_FFMPEG_LOG`) without restarting the server, and the header shows the new label (US6.3);
  - `q` → the fake whisper-server process is gone, ffmpeg is gone, and the presence disappears from the snapshot (US6.6).

### Implementation for User Story 6

- [X] T053 [US6] Extend the SGR mouse decoding so wheel events (buttons 64 and 65) are emitted alongside clicks: either extend `keys()` in `src/signin.ts`, or move it to a shared `src/terminal_keys.ts` used by both `src/signin.ts` and `src/voice/ui.ts`, keeping the sign-in behavior unchanged
- [X] T054 [US6] Add `listDevices()` to `src/voice/capture.ts`:
  - **macOS**: parse the stderr of `ffmpeg -f avfoundation -list_devices true -i ""` (the lines under "AVFoundation audio devices:") and mark the default asynchronously from `system_profiler SPAudioDataType -json` (`coreaudio_default_audio_input_device`).
  - **Linux**: `pactl list short sources` without `.monitor` entries, with the default from `pactl get-default-source`.
  - **Fallback**: on parse failure, return only the "default" entry with a notice.

  Add `switch(device)`, which restarts only the capture process. Unit tests in `src/voice/capture.test.ts` with recorded tool outputs.
- [X] T055 [US6] Add the UI controls to `src/voice/ui.ts`:
  - `+`/`-` and the wheel over the meter row call `level.step`, and the result goes to `segmenter.setThreshold`. The change is live only and never written to `voice.json` (FR-025).
  - `d` opens a device picker overlay (arrows, Enter, Esc) that calls `capture.switch` and updates the header.
  - PgUp/PgDn scroll the history, with a scrollbar from `src/scroll_thumb.ts`.

**Checkpoint**: all user stories are functional.

---

## Phase 9: Polish & Cross-Cutting Concerns

- [X] T056 [P] Write the user guide `docs/voice.md`, linked from `docs/reference.md`. It covers:
  - setup per platform (`brew install whisper-cpp ffmpeg`, Linux packages);
  - local use and `--ssh`;
  - the `voice.json` fields and flags;
  - command words;
  - mute (`prefix M`, indicator);
  - troubleshooting (microphone permission, port in use, old remote, filter reminder).
- [X] T057 [P] Update `docs/reference.md`: add the `voice-mute` row to "All shortcuts" (per the `corgi keys` output); add `voice.json`, the model cache `${XDG_CACHE_HOME:-~/.cache}/corgi/voice/` and `voice.log` to the state table; add `corgi voice` to the command overview
- [X] T058 [P] Update `docs/workspaces.md` (prefix m mutes sounds, prefix M mutes voice), and add one sentence to the Logging paragraph of `AGENTS.md` saying `corgi voice --verbose` writes its own `voice.log`
- [X] T059 Run `bun format.ts`, `bun typecheck.ts`, `bun test src`, `bun build.ts --test` and `bun integration.ts voice voice_bridge` plus the suites touching viewer sync and reloads (`bun integration.ts reloads viewer_sync`). Rerun failures with `--jobs 1` before investigating. Also verify FR-032: `rg -i "cc-deck|cc_deck|ccdeck" src tests assets docs` must return no matches outside `docs/voice.md` acknowledgements (if any), and `rg -n "\.cache/cc-deck|cc-deck:voice" src tests` must return nothing
- [X] T060 Check, in the `reloads` integration suite or a new case in `tests/voice.test.ts`, that a live `corgi reload` closes the voice watch connection, that voice mode reconnects within 5 s, and that `src/fixtures/handoff.schema` is unchanged
- [ ] T061 Walk through `specs/001-voice-dictation/quickstart.md` sections 2 to 6 with a real microphone and Whisper on macOS, with `--verbose`. Record the SC-001 to SC-006 results using the measurement procedures in quickstart.md section 5 (latencies from `voice.log` `deliver_ms` and the segment end timestamps, the 10-minute noise run, 20 command attempts per word), and note anything that missed its target as a follow-up

---

## Phase 10: User Story 7 - Keep the end of a sentence over background music (Priority: P2)

*(Added 2026-11-11; design in plan.md "Post-roll extension" and research.md R15.)*

**Goal**: quiet sentence endings under the threshold survive: a configurable post-roll (default 1 s, `Infinity` = whole pause) replaces the fixed 0.3 s trim and also sets the speech filter's padding per request; the verbose log shows what was cut.

**Independent Test**: segmenter tests replay generated audio with a quiet tail under the threshold: kept with the default post-roll, dropped with 0.3 s. Then quickstart section 5a in the real voice UI.

### Tests and implementation for User Story 7

- [X] T062 [US7] Write the post-roll tests in `src/voice/segmenter.test.ts` first (they fail until T063), building audio with `make_pcm` helpers; the quiet tail is `tone(0.8, 0.005)` (threshold 44 is about RMS 0.0154):
  - Loud speech, then 0.8 s of quiet tail under the threshold, then silence longer than the window: with the default post-roll (1 s) the segment includes the whole tail; with `post_roll: 0.3` it ends 0.3 s after the last burst.
  - `post_roll: Infinity` keeps everything up to the end of the silence window (`dropped` is 0); `post_roll: 5` with `silence: 2.5` behaves the same; `post_roll: 0` keeps nothing after the last burst.
  - A peak shorter than `burst` inside the tail does not move the cut point.
  - A capped 30 s segment reports `dropped: 0` and is untrimmed.
  - `Segment.post_roll` is `min(post_roll, silence window)` at the moment the utterance ended; `kept` and `dropped` are seconds after the last loud stretch; `setTiming("post_roll", s)` applies from the next utterance end.
  - The segment comes out on the same frame for `post_roll: 0.3` and `Infinity` (post-roll never changes when an utterance ends).
  - With `burst` longer than the first loud run, the cut is anchored at that first run.
  - Whole pause after the silence window changes mid-utterance keeps the pause up to the new window.
  - Update the existing expectations that assumed 0.3 s of kept silence: `segmenter.test.ts` lines 22-23, 40, 45, 53, 56, 103-104, 109-110, 126 and 139 (for example 2.1 s becomes 2.8 s with the 1 s default), or pass `post_roll: 0.3` where the test is about something else.
- [X] T063 [US7] Implement post-roll in `src/voice/segmenter.ts` (depends on T062):
  - `Timing` gains `post_roll`; `default_timing.post_roll = 1`. Document it in the `Timing` comment beside `pre_roll`.
  - Replace the `trail_frames` constant with a `post_roll_frames` field set by `Math.round((seconds * 1000) / frame_ms)` (not `frames()`, which floors at one frame); `Infinity` stays `Infinity`.
  - On the silence end, keep `Math.min(post_roll_frames, tail)` frames after the last burst; `setTiming("post_roll", s)` updates the field.
  - `Segment` gains `post_roll` (effective seconds, `min(post_roll, silence window)`), `kept` and `dropped` (seconds after the last loud stretch); the cap path reports `kept` = tail and `dropped: 0`.
- [X] T064 [US7] Accept `post_roll` in `src/voice/settings.ts` with tests in `src/voice/settings.test.ts` (depends on T063, whose `default_timing.post_roll` `defaults()` spreads): "a number of seconds from 0 to 10, or the string `"pause"` for whole pause" (`"pause"` maps to `Infinity`); anything else gives the notice `voice.json: "post_roll" must be 0..10 or "pause"; using 1` and the default. `VoiceSettings` gains `post_roll: number`; `defaults()` takes it from `default_timing`. No flag in `merge`. Tests: 0, 10, 1.2 and `"pause"` are accepted; `"Pause"`, `null`, -0.1, 10.5 and `"1"` are rejected with the notice; update the two `toEqual` default expectations.
- [X] T065 [P] [US7] Extend `Server.transcribe` in `src/voice/whisper.ts` with tests in `src/voice/whisper.test.ts`:
  - `transcribe(wav, { timeoutMs?, padMs?, segments? })` appends `vad_speech_pad_ms` (integer ms) when `padMs` is given.
  - `response_format` stays `json`, and is `verbose_json` only when `segments` is true (`--verbose`): verbose_json triggers a language-detection pass that costs 30 ms on base.en and 420 ms on large-v3-turbo.
  - Return `{ text, speech_end? }`: `speech_end` is the last `segments[].end` (seconds) when it is a number; `text` is trimmed as before (verbose_json joins segments with `\n`, which `text.clean` turns into a space); a reply without `text` still throws `TranscriptionFailed`; a segment without a numeric `end` leaves `speech_end` unset.
  - `Server` cannot be stubbed (private constructor), so extend `tests/fixtures/voice/whisper-server`: `CORGI_FAKE_WHISPER_MODE=segments:<end>` answers `{ text, segments: [{ end }] }`, and `no_end` answers a segment without `end`. Assert the form fields through `CORGI_FAKE_WHISPER_LOG`, and update the existing assertion at `whisper.test.ts:67` (`response_format: "json"`, plus `vad_speech_pad_ms` when given).
- [X] T066 [US7] Pass the padding and log the cut in `src/voice/session.ts` with tests in `src/voice/session.test.ts` (depends on T063, T065):
  - The transcriber dependency becomes `transcribe(wav, opts: { padMs: number }) => Promise<{ text: string; speech_end?: number }>`; the session passes `padMs = Math.max(30, Math.round(segment.post_roll * 1000))` from the segment being transcribed, so a queued utterance keeps its own post-roll.
  - `Utterance` gains `cut: { post_roll, kept, dropped }` and `speech_end?`; `finish()` appends `post_roll=1s kept=0.62s dropped=1.88s` and, when known, `speech_end=2.41s` to the existing log line. `post_roll` is the effective seconds the cut used (whole pause logs the silence window); values are rounded to two decimals (the real server answers `4.2700000000000005`).
  - Tests: padMs follows the segment (500 with the tests' `silence: 0.5` and the default post-roll; 30 for post-roll 0); a queued utterance keeps its post-roll after `setTiming`; the log line format and rounding.
  - Update the fake transcribers in `session.test.ts` to the new shape.
- [X] T067 [US7] Wire post-roll in `src/voice/main.ts` (depends on T064, T066): add `post_roll: s.post_roll` to the segmenter timing, and forward the session's `opts` to `server.transcribe(wav, { padMs: opts.padMs, segments: given.verbose })`.
- [X] T068 [US7] Add the post-roll option to `src/voice/ui.ts` with tests in `src/voice/ui.test.ts` (depends on T063):
  - `option_lines` line one becomes `["silence", "burst", "post_roll", "filter"]`; `option_names.post_roll = "post-roll"`; the column loop runs to the longest line instead of a fixed 3.
  - `choices.post_roll = [0.3, 0.5, 0.75, 1, 1.5, 2, Infinity]`; a value from voice.json joins the menu as for the other timings.
  - Labels derive from the value: `Infinity` reads `pause` on the options line and `whole pause` in the menu; `menuBox` sizes the menu by those labels.
  - A help overlay entry after `burst`: post-roll keeps audio after the last loud stretch so quiet sentence endings reach Whisper, and is also the speech filter's padding; longer keeps more of a soft ending but sends more background sound, which can become a stray word; `whole pause` keeps everything up to the end of the silence window.
  - Tests: the first options line shows `post-roll 1 s` between burst and filter; clicking it opens a menu ending in `whole pause`; choosing it calls `setTiming("post_roll", Infinity)` and the line shows `pause`; `?` lists post-roll; a non-standard value (1.2) joins the menu; a starting value of `Infinity` (voice.json `"pause"`) shows `pause`; at 72 columns the line clips without wrapping or breaking other rows.
  - Trade-off (research R15): the filter value moves from cell 55 to 74, so the filter column needs about 77 columns (about 58 before), and post-roll shows fully only from 80.
- [X] T069 [P] [US7] Document post-roll in `docs/voice.md`: the `Options` row (silence, burst, post-roll, filter), the voice.json example (`"post_roll": 1`), the settings table row (`post_roll`: 1 second, 0 to 10 or `"pause"`; audio kept after you stop being loud, also the speech filter's padding), and a troubleshooting line: if sentence endings are lost with music or a raised threshold, lengthen post-roll or choose `whole pause`, and read `kept=`/`speech_end=` in voice.log. Also update the `--verbose` paragraph (`docs/voice.md` around line 169) to list the cut fields.
- [X] T070 [US7] Validate (depends on T062 to T069): `bun format.ts`, `bun typecheck.ts`, `bun test src`, then `bun build.ts --test` and `bun integration.ts voice voice_bridge` (rerun a failing suite with `--jobs 1`). Fix any integration expectation that assumed the 0.3 s trim. Quickstart section 5a and SC-009/SC-010 are manual: T071.

- [ ] T071 [US7] Manual check with a real microphone and whisper-server (walkthrough, after T070): run quickstart section 5a, then measure SC-009 (at least 19 of 20 soft endings delivered) and SC-010 (`transcribe_ms + deliver_ms` at most 2300 ms) from `voice.log`, and record the results in `specs/001-voice-dictation/review-code.md`.

**Checkpoint**: post-roll works live from the UI and voice.json, the filter pads to match, and voice.log explains any remaining cut.

---

## Phase 11: User Story 8 - Gauge the threshold (Priority: P3)

*(Added 2026-11-11; design in plan.md "Threshold gauge" and research.md R16.)*

**Goal**: `t` listens to the background for 10 s, sets the threshold to the lowest value at which that audio starts no utterance plus 2 (never below `min(44, old)`), with a corgi animation, an honest warning and a history row.

**Independent Test**: `gauge.test.ts` replays generated music and checks the chosen threshold; then quickstart section 5b in the real voice UI.

### Tests and implementation for User Story 8

- [X] T072 [US8] Extend `src/voice/segmenter.ts` with tests in `src/voice/segmenter.test.ts`:
  - Read access to the current threshold and timings for a replay with the same settings: store the threshold's percent and the `Timing` seconds exactly as given (`percent`, `timing`), not converted back from RMS (44 would come back as 44.000000000000014). Test that `percent === 45` exactly after `setThreshold(45)`.
  - A `counts` getter: true while recording with at least `min_speech` of speech frames (an utterance that would be sent if its silence window closed now).
  - `Segment.peak`: the 90th-percentile frame level on the 0 to 100 scale (`level.rmsToPercent`) over the segment's frames up to the end of its last loud stretch (pre-roll included, post-roll tail excluded, so a short utterance under whole pause is not dominated by its pause), computed in `take()`.
  - Tests: `counts` for a run shorter and longer than `min_speech`, and for steady loud audio that never pauses; `peak` for a tone at a known level, and for a short utterance with `post_roll: Infinity` (the pause does not lower it).
- [X] T073 [US8] Create `src/voice/gauge.ts` with tests in `src/voice/gauge.test.ts` (depends on T072):
  - `choose(frames: Int16Array[], timing: Timing, old: number)` returns `{ threshold, loudest, outcome }`. For each whole threshold from 100 down to 0, push all frames through a fresh `Segmenter` with `timing`; it "starts an utterance" when it returns a segment or ends with `counts` true. The first threshold from the top that starts one gives `answer = that + 1` (0 if none does); `threshold = clamp(answer + 2, Math.min(level.default_threshold, old), 100)`. If threshold 100 already starts one: `outcome: "too_loud"` and `threshold: old`.
  - `warn(peaks: number[], threshold: number)` looks at the last up to 10 peaks and returns `"applied_quiet_speech"` when more than half of those are below `threshold`, `"no_speech_to_compare"` when `peaks` is empty, else `"applied"`.
  - `outcome` is the union `"applied" | "applied_quiet_speech" | "no_speech_to_compare" | "too_loud" | "mic_failed"` (data-model.md).
  - Add a seeded `music(seconds, seed)` helper to `tests/fixtures/voice/make_pcm.ts`: varying tones and beats with no 2.5 s pause.
  - Tests, fed frame by frame without a clock:
    - A steady tone between whole levels (for example at 55.5 on the scale) gives 58; compute expected values from the measured frame level rather than assuming exact levels.
    - Seeded music loud enough for an unclamped result (between 46 and 98): the FR-037 property directly: replaying it at `result - 2` and every higher threshold starts nothing, and at `result - 3` starts an utterance (the `counts` case included).
    - The US8 Independent Test: gauge on the first 10 s of 40 s of seeded music, then push the remaining 30 s through a fresh `Segmenter` at the result: no segment and `counts` false at the end.
    - Silence gives `level.default_threshold` (44); silence with `old` 30 gives 30; silence with `old` 60 gives 44; audio louder than threshold 100 gives `too_loud` with `old`.
    - `warn`: 10 peaks with 6 below and 5 below; 3 peaks with 2 below (warns); none (`no_speech_to_compare`).
- [X] T074 [P] [US8] Add the gauge animation to `src/corgi_animation.ts` with tests in `src/corgi_animation.test.ts`, and a `gauge` clip to `tools/anim.ts`:
  - `gaugeScene(cells: number, progress: number, ms: number)` returns the corgi's column along a meter of `cells` cells (from 0 at progress 0 to the last cell at 1) and its sprite, `frames.sniff[Math.floor(ms / 200) % frames.sniff.length]`.
  - `writeGauge(width: number, ms: number, seed: number)` draws one standalone row (it fits `tools/anim.ts`'s `row()` helper): the sniffing corgi walking in front of a 20-cell meter of generated, seeded music levels, the high-water tick, a countdown from 10 s, then the marker gliding to the chosen threshold with the number counting. When `width` leaves no room for the corgi's 6 cells beside the meter and countdown, it draws them without the corgi.
  - Keep the module safe for browsers and QML: no BigInt literals, no `Intl`; colors from `palette.ts` tokens.
  - The `tools/anim.ts` clip `gauge` ("the voice gauge listening to music, then setting the threshold") lasts 10 s plus the glide and honors `--width` and `--seed`.
  - Tests: the corgi at the first cell at progress 0 and the last at 1; the sprite changes every 200 ms; the row's display width stays within `width`; the same seed gives the same output; width 12 shows no corgi; the end of the clip shows the final value.
- [X] T075 [US8] Run the gauge in `src/voice/session.ts` with tests in `src/voice/session.test.ts` (depends on T072, T073):
  - `startGauge()` checks `this.mic` (not `available`, which also covers the server) and returns the microphone problem, starting nothing, when it is set; otherwise it calls `segmenter.abort()`, marks only `this.current` dropped without a history row (not `discard()`, which would also mark utterances in transcription as muted), and sets `gauge = { frames: [], loudest: 0, progress: 0 }`.
  - While `gauge` is set, `frame()` keeps the level meter moving, sets `pause = 0`, and collects the frame and the loudest level instead of feeding the segmenter; this branch runs before the `muted || !available || !viewer` early return, so mute, a missing viewer, a lost link and a crashed server do not stop it; utterances already transcribing finish and are delivered. After 500 frames it calls `gauge.choose` with the segmenter's timings and threshold, then `gauge.warn` with the `peak` of the last 10 delivered utterances, applies the result through `segmenter.setThreshold`, appends a `GaugeRow` `{ at, old, threshold, loudest, outcome, took_ms }` to `gauges`, logs `gauge: threshold 44 → 58 loudest=55 outcome=applied took_ms=10012` (one line for every outcome, including `too_loud` and `mic_failed`), and clears `gauge`.
  - `cancelGauge()` clears it without a row or threshold change. A microphone failure during a gauge ends it with a `mic_failed` row and no change; hook it in `setAvailable` for microphone problems, not in `availability()`, which a server crash also calls. Delivered utterances keep `peak`.
  - Tests: start refused without a microphone; the utterance being recorded is dropped without a row while one already in transcription is still delivered; a gauge started while muted, with no viewer, with the link lost and with the server crashed still completes; nothing is segmented during a gauge; a mute toggle keeps it running; 500 frames of a tone apply the expected threshold and row; cancel; microphone failure; the log line; `peak` kept on delivered utterances.
- [X] T076 [US8] Add the gauge to `src/voice/ui.ts` with tests in `src/voice/ui.test.ts` (depends on T074, T075):
  - `t` calls `session.startGauge()`. The footer gains `["t", "gauge"]` right after `["+ -", "threshold"]`; during a gauge the footer shows `esc cancel`, `? help` and `m mute` only.
  - While a gauge runs, only Esc, `q`, Ctrl+C (cancel via `session.cancelGauge()`), `?` and `m` act; `+`/`-`, the wheel, option menus and the device picker are ignored. With the help overlay open, Esc, `q` and `?` close the help first and the gauge keeps running. `q` does not quit while a gauge runs (FR-027).
  - Drawing: the corgi from `gaugeScene` on the pause row under the meter, a high-water tick at the loudest cell, `T:` showing the seconds left; when a new `GaugeRow` arrives, `this.threshold` takes the new value at once (so `+` right after a result gives the new value plus 2) and a separate displayed value glides from old to new, one meter cell per 50 ms of an injected `now`, with `T:` counting, ending at exactly the new value. The corgi's sniff frame comes from the gauge's frame count times 20 ms, not from paints. Gauge rows from `session.gauges` are merged into the history by time, with these exact texts: `threshold 44 → 58 (gauged)` (applied); `threshold 44 → 58 (gauged; your speech was mostly quieter, turn the music down)` (applied_quiet_speech, warm); `threshold 44 → 58 (gauged; no speech yet to compare)` (no_speech_to_compare); `threshold stays 44 (music too loud to gauge)` (too_loud, warm); `threshold stays 44 (gauge stopped: microphone failed)` (mic_failed, hot). Colors from `palette.ts` tokens as the history's other rows use them.
  - Add a help overlay entry for the gauge. No change to `src/voice/main.ts`.
  - `t` without a microphone: the microphone problem already shows in the status line; `t` changes nothing else. Clicking the mute note during a gauge counts as `m` (mute toggles, the gauge keeps running).
  - At 80 columns `t gauge` pushes `d device` off the footer, while the microphone message still mentions `d`; the spec accepts this, and a test pins it.
  - Tests: `t` starts a gauge and shows the countdown; keys ignored and accepted during it; help-overlay order; footer during and after; the glide ends at the new value; the merged history row; the meter row and `T:` at 37 columns; `+` right after a result; the footer at 80 columns.
- [X] T077 [P] [US8] Document the gauge in `docs/voice.md`: `t` in the keys table, a short "Gauge the threshold" paragraph (stay quiet for 10 s with the music playing; session only; never below 44; the warning; Esc cancels), and a troubleshooting row ("music starts recordings: press `t`").
- [X] T078 [US8] Validate (depends on T072 to T077): `bun format.ts`, `bun typecheck.ts`, `bun test src`, then `bun build.ts --test` and `bun integration.ts voice voice_bridge` (rerun a failing suite with `--jobs 1`); `script -q /dev/null bun tools/anim.ts gauge --once --speed 20` plays without errors (the tool needs a terminal).
- [ ] T079 [US8] Manual check with a real microphone and music (walkthrough, after T078): quickstart section 5b, SC-012 (10 gauges, at least 9 followed by 30 s of music with no utterance) and SC-013 (threshold and row within 11 s, read from `took_ms=` in voice.log), recorded in `specs/001-voice-dictation/review-code.md`.

**Checkpoint**: `t` sets the threshold above the music in one step, with the corgi, and says when it cannot help.

---

## Dependencies & Execution Order

### Phase Dependencies

- *(2026-11-11)* Phase 10 (US7) and Phase 11 (US8) come after the finished phases 1 to 9; Phase 11 builds on Phase 10's segmenter and session changes.

- **Setup (Phase 1)**: none.
- **Foundational (Phase 2)**: depends on Setup. Blocks all stories.
  - Within it, T012 depends on T007.
  - T016 depends on T014 and T015.
  - T018 depends on T016 and T017.
- **US1 (Phase 3)**: depends on Foundational.
- **US2 (Phase 4)**: depends on Foundational (T013) only, so it can run in parallel with US1. T032 touches `src/voice/main.ts` after T027.
- **US3 (Phase 5)**: depends on US1 (T022 target path, T025 session).
- **US4 (Phase 6)**: depends on US1 (T025, T027). It is independent of US3 and US5, and their behavior carries over automatically through `VoiceLink`.
- **US5 (Phase 7)**: depends on Foundational for the daemon and viewer parts (T044 to T048, T050), and on US1 for T049.
- **US6 (Phase 8)**: depends on US1 (T024, T026).
- **Polish (Phase 9)**: depends on all desired stories.

### User Story Dependencies

- **User Story 8 (threshold gauge, added 2026-11-11)**: builds on US6 and US7. Order: T072 → T073 → T075 → T076; T074 in parallel with T072 to T075; T077 any time; T078 after all; T079 by hand last.

- **User Story 7 (post-roll, added 2026-11-11)**: builds on the finished US1 and US6 code. Order: T062 → T063; T065 in parallel with T063/T064; T066 after T063 and T065; T067 after T064 and T066; T064 after T063; T068 after T063; T069 any time; T070 after all of them; T071 by hand last.

```text
Setup → Foundational ─┬─ US1 ─┬─ US3
                      │       ├─ US4
                      │       ├─ US5 (T049)
                      │       └─ US6
                      ├─ US2
                      └─ US5 (daemon + viewer: T044 to T048, T050)
```

### Within Each User Story

- Tests first, and they must fail.
- Daemon handler before voice-side wiring.
- Session before UI before `main.ts`.

---

## Parallel Examples

**Phase 1**: T002, T003, T004, T005 (separate fixture files).

**Phase 2**: T007, T008, T009, T010, T011, T013 together (separate pure modules); then T012, T014 to T017.

**User Story 1**:

```text
Tests:  T019, T020, T021
Impl:   T023 (whisper.ts) and T024 (capture.ts) in parallel, after T022
```

**User Story 5**:

```text
T045 (action.ts), T046 (bindings.ts), T050 (shortcut_help.ts) in parallel
then T047 (sidebar.ts) → T048 (render.ts/controller.ts)
```

**Across stories**: once Foundational is done, US2 (setup) and the daemon and viewer half of US5 can proceed alongside US1.

---

## Implementation Strategy

### MVP First (User Story 1 + 2)

1. Phase 1 and Phase 2.
2. Phase 3 (US1): local dictation with the fakes, then a real microphone.
3. Phase 4 (US2): setup, so real users can get models.
4. **Stop and validate**: quickstart sections 2 and 3 (first rows). This is a shippable MVP.

### Incremental Delivery

0. *(2026-11-11)* Phase 10 (US7, post-roll) lands on the finished US1/US6 code, then Phase 11 (US8, threshold gauge).

1. US3 (commands), then US5 (mute and indicator): the hands-free daily loop.
2. US4 (remote).
3. US6 (tuning and picker).
4. Polish: docs, the full suites, the reload check, the manual quickstart.

---

## Notes

- [P] means different files and no dependency on an unfinished task.
- The protocol fixtures (T014) must be updated in the same change as the ops, or `core_schema.test.ts` fails.
- Never reuse cc-deck code, paths, binaries or protocols (FR-032). The behavior references are in research.md.
- Commit per logical change, following the AGENTS.md commit style (for example `voice: type dictated text into the last-active viewer`). The final commit's Compatibility paragraph states: runtime protocol 3 unchanged, new ops and an optional `snapshot.voice` field, viewer protocol and saved formats unchanged.
