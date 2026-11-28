# Contract: `voice.json`

**Path**: `${XDG_STATE_HOME:-$HOME/.local/state}/corgi/voice.json`, on the machine where `corgi voice` runs. It is read once at start. Voice mode never writes it; users edit it by hand.

**Example**:

```json
{
  "threshold": 44,
  "silence": 2.5,
  "pre_roll": 0.3,
  "post_roll": 1,
  "min_speech": 0.2,
  "burst": 0.1,
  "model": "base.en",
  "port": 8234,
  "speech_filter": true,
  "device": null
}
```

- Every field is optional; [data-model.md](../data-model.md#voicesettings-voice-side-voicejson) lists the defaults and ranges.
- An invalid field falls back to its default, and the UI shows one notice per field: `voice.json: "threshold" must be 0..100; using 44`.
- A file that is not valid JSON, or not an object, is ignored with one notice.
- `post_roll` takes seconds (0 to 10) or `"pause"` to keep the whole pause; there is no flag for it.
- Files over 64 KiB are ignored, like `viewer.json`.
- Unknown keys are ignored, including `commands` from builds that had spoken command words.

**Model cache**: `${XDG_CACHE_HOME:-$HOME/.cache}/corgi/voice/`, holding `ggml-<model>.bin` and `ggml-silero-v6.2.0.bin`.

**Verbose log**: `${XDG_STATE_HOME:-$HOME/.local/state}/corgi/voice.log`, appended, only with `--verbose`.

All three paths are added to the state table in `docs/reference.md`.
