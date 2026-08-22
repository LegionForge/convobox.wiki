# Related Projects

ConvoBox is not the first attempt at voice-driven coding agents. This page
is a wiki-native summary; the fully detailed, continuously updated version
is [docs/PRIOR-ART.md](https://github.com/LegionForge/convobox/blob/main/docs/PRIOR-ART.md).

## The gap ConvoBox is trying to fill

None of the projects below combine **backend-agnostic** *and*
**local-first** (both STT and TTS, not just one direction) *and*
**full-duplex** (continuous listening with barge-in, not push-to-talk) *and*
**voice-native safety gating** (a spoken safeword hard-stop, voice
approval-gating for destructive tool calls) in one project. That
combination — not just "voice for a coding agent," which Anthropic and
OpenAI now both ship for free — is what ConvoBox is chasing.

## Closest relatives

| Project | Shape | How it differs from ConvoBox |
|---|---|---|
| [VoiceMode](https://github.com/mbailey/voicemode) | 1.3k★, largest on this list. Whisper + Kokoro, local-first, ships as a **Claude Code plugin** reaching any MCP-aware host | **Turn-based / agent-initiated** — the agent calls a tool to start a turn. ConvoBox listens continuously and can barge in mid-response |
| [opencode-voice](https://github.com/renjfk/opencode-voice) | 58★, community plugin, local Whisper + Piper, both directions, opencode-specific | Same idea as ConvoBox but scoped to one backend; ConvoBox is backend-agnostic across Claude Code, Codex, and opencode |
| [AgentsRoom](https://agentsroom.dev/) | Commercial (free tier + €6.99/mo), 9 CLI providers, real two-way voice, 19-language dictation, PreToolUse-hook guardrails, **mobile companion app over an E2E-encrypted relay** | Voice STT/TTS routes through AgentsRoom's own backend, not confirmed on-device — not local-first the way ConvoBox is. Safety is generic hook-based guardrails, not a voice-native safeword/approval gate |
| [duck_talk](https://github.com/dhuynh95/duck_talk) | Real-time voice for Claude Code, built on cloud Gemini Live | Cloud-dependent, not local-first |
| Claude Code `/voice` · Codex CLI dictation · Aider `/voice` | Native, free, push-to-talk dictation (speech in only, no spoken output) | One-directional, one backend each, no continuous listening or safety gating |

## Building blocks ConvoBox leans on (not competitors)

[RealtimeSTT / RealtimeTTS / RealtimeVoiceChat](https://github.com/KoljaB) —
low-latency local STT/TTS/VAD/barge-in components.
[RealtimeVoiceChat](https://github.com/KoljaB/RealtimeVoiceChat) specifically
already implements most of ConvoBox's own Phase 2 roadmap (browser client,
Dockerized VAD→STT→LLM→TTS server, full-duplex with barge-in) pointed at a
chat LLM instead of a coding agent — forking it and swapping in ConvoBox's
orchestrator is an open option, see
[docs/ROADMAP.md](https://github.com/LegionForge/convobox/blob/main/docs/ROADMAP.md).

Docker-native alternatives if a piecemeal approach wins out:
[docker-whisper](https://github.com/hwdsl2/docker-whisper),
[LocalAI](https://localai.io) (OpenAI-compatible STT/TTS/Realtime API),
[OpenVoiceOS](https://github.com/OpenVoiceOS/ovos-docker-stt).

## A note on durability (corrected 2026-08-21)

opencode's maintainers closed the most-requested native-voice feature
request as not planned. This page used to argue that made native opencode
voice support a standing gap ConvoBox could keep filling — **that's now
falsified**: opencode-voice (above) is exactly that gap, filled by a third
party, already shipping. The narrower point that survives: opencode itself
still won't ship first-party voice, so a third-party project filling that
role isn't racing a vendor feature that might land any month — but ConvoBox
is no longer the only project occupying that space for opencode
specifically.

## The hardest open problem: self-barge-in / AEC

Open-speaker acoustic echo cancellation — keeping the assistant's own TTS
output from being picked back up by the mic and misread as user speech — is
a real, unsolved acoustic problem, confirmed independently on both macOS and
Windows on different hardware. Nearly every comparable tool above avoids it
entirely by using push-to-talk; ConvoBox's open-mic, full-duplex design is a
real differentiator, and this is the direct cost of attempting it.

The research is a living log, not a closed issue:
[Discussion #324 — open-speaker AEC research](https://github.com/LegionForge/convobox/discussions/324) ·
[Issue #323 — try WebRTC APM's AGC](https://github.com/LegionForge/convobox/issues/323) ·
[docs/KNOWN-ISSUES.md](https://github.com/LegionForge/convobox/blob/main/docs/KNOWN-ISSUES.md).

---

*Wiki pages: [Home](Home) · [Quickstart](Quickstart) · [Architecture](Architecture) ·
[Getting Started](Getting-Started) · [Settings](Settings) ·
[Acknowledgements](Acknowledgements) ·
[Related Projects](Related-Projects)*
