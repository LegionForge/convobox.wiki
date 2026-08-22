# ConvoBox Wiki

**ConvoBox is a local, backend-agnostic voice frontend for CLI coding
agents.** You talk; it drives Claude Code, Codex, or OpenCode. Speech-to-text
and text-to-speech run on your machine — no audio leaves it for the core
loop. MIT licensed, by [LegionForge](https://legionforge.org).

This wiki is the **orientation layer**. It does not restate the
[README](https://github.com/LegionForge/convobox/blob/main/README.md) or the
[LegionForge docs page](https://docs.legionforge.org/apps/convobox/) — it
tells you *where each kind of answer lives* and gives you the two tables
(backend capabilities, permission modes) that are currently spread across
several files in the repo.

- **Repo:** https://github.com/LegionForge/convobox
- **Version:** 0.4.0 -- the first release published to PyPI as
  [`legionforge-convobox`](https://pypi.org/project/legionforge-convobox/)
- **Requires:** Python 3.12+, plus a coding-agent CLI you can already run

---

## Start here

| I want to… | Go to |
|---|---|
| Hear it work in 60 seconds, no mic | [README → Quick Start](https://github.com/LegionForge/convobox#quick-start) |
| Install, pick a voice, pick an audio device | [docs/QUICKSTART.md](https://github.com/LegionForge/convobox/blob/main/docs/QUICKSTART.md) |
| Understand the pipeline | [Architecture](Architecture) · [docs/ARCHITECTURE.md](https://github.com/LegionForge/convobox/blob/main/docs/ARCHITECTURE.md) |
| Know what's actually tested vs. merely implemented | [docs/STATUS.md](https://github.com/LegionForge/convobox/blob/main/docs/STATUS.md) |
| Find out if my problem is already known | [docs/KNOWN-ISSUES.md](https://github.com/LegionForge/convobox/blob/main/docs/KNOWN-ISSUES.md) |
| Read the safety model before granting write access | [Safety model](#safety-model) below |
| Use the browser UI | [docs/WEB-UI-USAGE.md](https://github.com/LegionForge/convobox/blob/main/docs/WEB-UI-USAGE.md) |
| Contribute code | [CONTRIBUTING.md](https://github.com/LegionForge/convobox/blob/main/CONTRIBUTING.md) · [AGENTS.md](https://github.com/LegionForge/convobox/blob/main/AGENTS.md) |
| Learn from what broke and why | [docs/field-notes/](https://github.com/LegionForge/convobox/tree/main/docs/field-notes) |

---

## Backend support at a glance

Three adapters, each verified against a live instance. They differ in more
than transport — the approval story is genuinely different per backend, and
that difference is a safety property, not a detail.

| | **Claude Code** | **Codex** | **OpenCode** |
|---|---|---|---|
| Transport | subprocess, bidirectional `stream-json` | `app-server` JSON-RPC over stdio | HTTP + SSE against `opencode serve` |
| Per-tool-call approval | Yes — voice-gated via a `PreToolUse` hook | Yes — native `execCommandApproval` / `applyPatchApproval` channel | **No such concept** — nothing to gate |
| `permission_mode` honored | Yes (maps to Claude's own modes) | Yes (injected as `-c` config overrides) | Not passed |
| Artifact pane (web UI) | Wired, live-verified | Not wired yet | Not wired yet |
| Force-kill (`kill_phrase`) | Reliable, 10/10 on Windows and macOS | Fixed on macOS 2026-08-18 (`ps` fallback, 20/20); **open Windows gap** with deliberately detached children | Not separately measured |

**Platforms:** Windows 11 is validated end to end. macOS has large parts
confirmed live (AEC, Kokoro TTS, real mic loop, safeword hard-stop with a
human speaker, all three backends) but stays in the not-yet-validated column
pending browser-driven web-UI testing and sustained everyday use. Linux is
implemented, not voice-validated.

Authoritative, dated detail for every cell above:
[docs/STATUS.md](https://github.com/LegionForge/convobox/blob/main/docs/STATUS.md).

---

## Safety model

ConvoBox assumes voice input is *less* trustworthy than keyboard input —
STT mishears, and an open mic picks up the room. Three independent
mechanisms follow from that.

### 1. Permission posture (`backend.permission_mode`)

One config key is the single source of truth for what the agent may do.
ConvoBox rejects a `backend.command` that carries a conflicting permission
flag rather than letting two sources silently disagree.

| Value | Intent | Claude Code | Codex | OpenCode |
|---|---|---|---|---|
| `plan` **(default)** | Read, explore, explain. No edits, no commands. | `--permission-mode plan` | `approval_policy=never`, `sandbox_mode=read-only` | n/a |
| `approve` | Agent may act, but each risky call is gated on a spoken approval phrase | `acceptEdits` + a ConvoBox `PreToolUse` hook | `approval_policy=untrusted`, `sandbox_mode=workspace-write` | n/a |
| `permissive` | Agent acts freely, no prompts | `bypassPermissions` | `approval_policy=never`, `sandbox_mode=workspace-write` | n/a |

Two gotchas worth knowing before you tune this:

- **MCP tools are a separate gate on Claude Code.** `permissive` does *not*
  cover them; only an exact per-server `permissions.allow` entry does, and it
  grants the whole server at once.
- **`plan` blocks ConvoBox's own artifact-pane MCP tools** headless, because
  `ExitPlanMode` doesn't work in `--print` mode. Use `permissive` or
  `approve` if you want the artifact pane.

Also set `backend.working_dir`. Unset, the agent runs in ConvoBox's own
directory and can modify its source — ConvoBox warns about this at startup,
and the warning is worth heeding. See
[docs/DESIGN-backend-sandboxing.md](https://github.com/LegionForge/convobox/blob/main/docs/DESIGN-backend-sandboxing.md).

### 2. The spoken escalation ladder

Four distinct spoken controls, deliberately not collapsed into one
"interrupt". Each is checked *before* any LLM sees the transcript — a
deterministic substring match, so no model can second-guess a stop.

| Rung | Default phrase(s) | What it does | Session survives? |
|---|---|---|---|
| Soft interject | *(any speech while the backend is busy)* | "oh, also—" routed as `send_interject`; must not derail the task | Yes |
| Pause listening | `stop listening`, `pause listening` | Hard-stops in-flight work, then ignores everything until the resume word | Yes |
| Resume | `resume listening` | Resumes listening | Yes |
| Hard stop (safeword) | `stop stop stop`, `abort abort abort` | Asks the backend to abort its current turn over its own channel | Yes |
| **Force kill** (`kill_phrase`, opt-in, unset by default) | e.g. `eject eject eject` | Force-kills the backend's OS process and ends the whole ConvoBox session. A real ejection, not a request — for when the polite path is itself wedged | **No**, and on Windows a deliberately detached/orphaned child of the backend process can survive the kill — [disclosed, unresolved](https://github.com/LegionForge/convobox/blob/main/docs/KNOWN-ISSUES.md) |

A word tripled — not a single word — is the anti-false-positive mechanism.
Keep that shape if you pick your own. And verify any phrase you choose
actually round-trips through STT first: `"ConvoBox"` itself was confidently
misheard as *"Control Box"* every single time.

**Known reliability limits, live-measured — corrected 2026-08-21:** the
single word `Athena` (the original default resume word) failed round-trip
transcription 3/5 in one macOS battery, and `halt halt halt` (a former
default hard-stop phrase) failed 4/5 — both were dropped as defaults for
exactly that reason. `resume listening` and `stop stop stop` / `abort abort
abort` are the current, more STT-reliable defaults. A misheard safeword can
also land on a pause phrase instead (same hard stop, different resulting
state). Full history in
[docs/KNOWN-ISSUES.md](https://github.com/LegionForge/convobox/blob/main/docs/KNOWN-ISSUES.md)
(now organized by section — Safety-critical, Stability, Speech pipeline,
Platform, Backend integration, Web UI, Cosmetic).

### 3. Local-first data handling

STT and TTS run on-device by default. The optional web UI binds to loopback
only and has **no authentication** — that is a deliberate same-machine trust
model, not an oversight. Its SQLite history contains raw transcripts,
approved commands, and tool output, and is gitignored by default. See
[docs/SECURITY.md](https://github.com/LegionForge/convobox/blob/main/docs/SECURITY.md).

---

## How this project documents itself

ConvoBox keeps an unusually complete written record. Knowing which document
answers which question saves a lot of searching:

| Document | Answers |
|---|---|
| `README.md` | What is this, how do I start, what's the current headline status |
| `docs/STATUS.md` | Narrative, dated progress — what landed when, and what was verified how |
| `CHANGELOG.md` | Formal per-release log |
| `docs/KNOWN-ISSUES.md` | Diagnosed problems deliberately deferred, with enough detail to resume without re-investigating |
| `docs/UAT-checklist.md` | The live-testing matrix and raw findings, numbered `[E*]`/`[L*]`/`[U*]` |
| `docs/field-notes/` | Findings distilled for *other people's* systems — problem → evidence → mechanism → what transfers |
| `docs/DESIGN-*.md` | Why a subsystem is shaped the way it is |
| `docs/ROADMAP.md` | Phased direction, explicitly not commitments |
| `AGENTS.md` | Rules binding any coding agent working the repo, each citing the incident that created it |

Two conventions worth calling out, because they are the reason the record is
usable rather than merely large:

- **Every claim is labeled by how it was verified** — `validated-live`,
  `diagnosed`, or `hypothesis`. A hypothesis is never published as a finding.
- **Every AI-assisted contribution is provenance-stamped** with tool,
  provider, and specific model id, alongside the human author. See
  [docs/AI-ATTRIBUTION.md](https://github.com/LegionForge/convobox/blob/main/docs/AI-ATTRIBUTION.md).

---

## Prior art

ConvoBox is not the first voice frontend for coding agents. VoiceMode (now
also a Claude Code plugin), opencode-voice, duck_talk, AgentsRoom, and the
built-in `/voice` in Claude Code, Codex CLI, and Aider are the closest
relatives. The combination ConvoBox is chasing — backend-agnostic *and*
local-first in both directions *and* full-duplex *and* voice-native safety
gating — is what none of them currently offer together. Full comparison and
a running research log on the hardest open problem (self-barge-in / AEC):
[Related Projects](Related-Projects) ·
[docs/PRIOR-ART.md](https://github.com/LegionForge/convobox/blob/main/docs/PRIOR-ART.md) ·
[Discussion: open-speaker AEC research](https://github.com/LegionForge/convobox/discussions/324).

---

*Wiki pages: [Home](Home) · [Quickstart](Quickstart) · [Architecture](Architecture) ·
[Getting Started](Getting-Started) · [Settings](Settings) ·
[Acknowledgements](Acknowledgements) ·
[Related Projects](Related-Projects)*
