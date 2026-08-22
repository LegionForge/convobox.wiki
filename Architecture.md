# Architecture

A short conceptual map. The rendered pipeline diagrams, the component stack,
and the pointers into the codebase live in
[docs/ARCHITECTURE.md](https://github.com/LegionForge/convobox/blob/main/docs/ARCHITECTURE.md);
this page explains the *shape* of the system and why it's cut that way.

---

## The one-sentence version

Microphone → VAD segmentation → local STT → **deterministic safety check** →
orchestrator → backend adapter → CLI coding agent → local TTS → speakers.

```mermaid
flowchart LR
    MIC([Mic]) --> VAD[VAD<br/>Silero]
    VAD -->|one utterance| STT[STT<br/>faster-whisper]
    STT --> SAFE{{Safeword check<br/>deterministic, no LLM}}
    SAFE -->|match| KILL[Hard stop / force kill]
    SAFE -->|no match| ORCH[Orchestrator<br/>busy/idle routing]
    ORCH --> AD[Backend adapter]
    AD --> CLI[(Claude Code / Codex / OpenCode)]
    CLI --> ORCH
    ORCH -->|prose only| TTS[TTS<br/>Kokoro]
    TTS --> SPK([Speakers])
    SPK -.acoustic feedback path.-> MIC
```

---

## Four design decisions that explain everything else

**1. The safety check sits between STT and the orchestrator, not inside it.**
A hard stop is a deterministic substring match on the raw transcript, before
any routing logic and before any model sees the text. This is deliberate: a
stop that an LLM could reinterpret is not a stop. The cost is that safeword
reliability inherits every input gate upstream of it — tune VAD carelessly
and you silently tune a safety control. That failure has happened live, and
is why the repo's own working agreements require re-testing the safeword
after any `vad.*` or `interaction.*` change.

**2. The adapter interface is deliberately tiny.** `send_text`,
`send_interject`, `send_hard_stop`, `is_busy`. Everything backend-specific —
transport, permission model, event shapes — lives behind it. Adding a backend
means implementing four methods against that CLI's *native structured
interface* (streamed JSON, an HTTP+SSE server, JSON-RPC), never by scraping
terminal output. PTY/keystroke scraping is the fallback of last resort.

**3. Two interrupt semantics, not one.** A soft interject ("oh, also—")
must not derail a long-running task. A hard stop must abort it immediately
and deterministically. Collapsing these into a single "interrupt" action
would make one of the two behave wrong. The orchestrator's busy/idle state is
what decides which one an utterance becomes.

**4. Code never gets spoken.** Backend replies pass through
`strip_code_for_speech` before TTS. Diffs and code blocks stay on screen;
only prose is synthesized. A voice interface that reads a patch aloud is
unusable, and the filter is cheaper than asking the model to self-censor.

---

## The acoustic problem is the hard part

The dashed feedback arrow in the diagram above is where most of this
project's investigation time has gone. With open speakers, the assistant's
own voice reaches the mic, gets transcribed, and can be treated as the user
speaking — a self-barge-in loop.

What has been established live, and is worth knowing before you tune anything:

- **Headphones sidestep the entire problem class.** The recommendation isn't
  a cop-out; it's the only complete fix currently available.
- **Headphone *type* doesn't matter much.** Bone-conduction and sealed
  over-ear were compared in the same room; the room dominates, not the
  transducer.
- **Under-cancelled echo can be loud enough for STT to transcribe real
  words** even while passing the AEC verdict — quiet enough to look cancelled,
  loud enough to become input.
- **Any barge-in preset other than `do-not-disturb` or `halt` requires AEC or
  headphones**, or the assistant will interrupt itself.

The full investigation, including two theories that survived verification and
were still wrong, is in
[docs/DESIGN-echo-and-barge-in.md](https://github.com/LegionForge/convobox/blob/main/docs/DESIGN-echo-and-barge-in.md)
and the dated
[field notes](https://github.com/LegionForge/convobox/tree/main/docs/field-notes).

---

## The optional web UI is beside the pipeline, not inside it

Off by default (`web.enabled` / `--web`), with zero effect on the core loop
when unused. It's a FastAPI app that taps the orchestrator's existing
`on_event` hook, fans events out over Server-Sent Events, and optionally
persists them to SQLite. The frontend is a **single self-contained HTML file**
— inline CSS and JS, no framework, no build step — mounted as static files
after every API route.

It has grown a real control plane: approve/deny/explain a pending tool call,
edit `convobox.yaml`, stop/resume listening, and quit the session. Each of
those was a deliberate, individually-verified extension of the no-auth
loopback trust model. Details:
[docs/WEB-UI-ARCHITECTURE.md](https://github.com/LegionForge/convobox/blob/main/docs/WEB-UI-ARCHITECTURE.md)
(design and build account),
[docs/WEB-UI-USAGE.md](https://github.com/LegionForge/convobox/blob/main/docs/WEB-UI-USAGE.md)
(end users),
[docs/WEB-UI-DEV.md](https://github.com/LegionForge/convobox/blob/main/docs/WEB-UI-DEV.md)
(contributors).

---

## Reading the code

`.tours/` contains three
[CodeTour](https://marketplace.visualstudio.com/items?itemName=vsls-contrib.codetour)
walkthroughs, and they're the fastest way in:

1. **Architecture & Data Flow** — one utterance through every stage, with the
   data handoff called out at each boundary.
2. **Review Findings: Security & Performance** — the concrete bugs a review
   pass found and fixed, visited in place.
3. **Extension Points** — where to plug in a new backend adapter or TTS
   engine, and just as importantly which modules are deliberately
   single-implementation and *not* extension points.

---

*Wiki pages: [Home](Home) · [Quickstart](Quickstart) · [Architecture](Architecture) ·
[Getting Started](Getting-Started) · [Settings](Settings) ·
[Acknowledgements](Acknowledgements) ·
[Related Projects](Related-Projects)*
