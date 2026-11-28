# Brainstorm Overview

Last updated: 2026-11-21

## Sessions

| # | Date | Topic | Status | Spec | Issue |
|---|------|-------|--------|------|-------|
| 01 | 2026-11-11 | voice-post-roll | spec-created | 001 (US7) | - |
| 02 | 2026-11-11 | threshold-gauge | active | - | - |
| 03 | 2026-11-21 | session-triage | active | - | - |

## Open Threads
- Can the installed whisper-server take filter settings per request, or does an older build need a restart or a version check? (from #01)
- "Whole pause" and post-roll longer than the silence window: clamp, or hide those menu values? (from #01)
- Should the filter's speech probability (0.5) also be lowered under music, or is padding enough? (from #01)
- Is a 1 s post-roll default right? Test with real music, ideally a replayable recorded clip. (from #01)
- Follow-up brainstorm: word-by-word output and models beyond Whisper (Parakeet, Moonshine, Qwen3-ASR as in Hex), including Corgi-side Silero. (from #01)
- How does the gauge detect that quiet speech would be cut without hearing the voice: a fixed upper bound, or an optional "say a sentence softly" phase? (from #02)
- Is 10 s of gauging and one key step of margin enough for music with quiet and loud passages? (from #02)
- Can the gauge run while muted, and what if the microphone fails or the user speaks during it? (from #02)
- Gauge once at startup when voice.json asks for it, or only on the key? (from #02)
- Inbox follow-ups: voice-filter-threshold-music (approach B), voice-speech-end-model (approach C). (from #02)
- Can the triage script reach `corgi grep`'s normalized conversation copy per session, or does Corgi need a read-only tail command? (from #03)
- Where does the triage skill live? Proposed: corgi repo next to `assets/corgi-skill.md`. (from #03)
- Staleness threshold, and is `changed_at` a good proxy for the user's last touch? (from #03)
- How is a session's start time determined: first transcript entry, or a new field? (from #03)
- What digest contract lets Ask Corgi `/triage` (B) consume it unchanged? (from #03)

## Parked Ideas
