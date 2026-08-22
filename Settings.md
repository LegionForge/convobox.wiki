# Settings

Every setting lives in one place — `convobox.yaml` — and there are three ways
to edit it. This page is about *which knob does what* and where the real
gotchas are; [Getting Started](Getting-Started) is the decision guide for
picking values the first time.

---

## Three ways to edit the same config

| Way | Command | Best for |
|---|---|---|
| Settings TUI | `python scripts/settings_tui.py` | Full-screen, keyboard-driven, works over SSH |
| Web UI Settings modal | the gear icon, with `--web` running | Editing from the browser companion view you're already looking at |
| Hand-edit the YAML | `cp convobox.example.yaml convobox.yaml` | Version-controlling your own config, or scripting setup |

The TUI and the web modal are **two renderers over one shared schema**
(`scripts/settings_tui.py`'s `SECTION_SPECS`) — every field, help text, and
validation rule is defined once and shown identically in both places. Edits
stage in memory; nothing touches disk until you explicitly save, and a save
backs up the previous file and validates before it replaces `convobox.yaml`.
If validation fails, the backup is restored and the failure is shown — you
never get left with a half-written config.

---

## The seven sections

| Section | Controls | The one thing worth knowing |
|---|---|---|
| **Audio** | Input/output device, sample rate, echo cancellation | Press `[t]` to actually record ~3s and play it back — the only way to confirm the mic picked you up before trusting a session to it |
| **STT** | faster-whisper model/device/precision, hotwords, hallucination mitigations | `hotwords` should list your resume word, safewords, and approval phrase — a short critical phrase is exactly what Whisper is most likely to hallucinate on a low-signal clip |
| **TTS** | Engine (Kokoro default / Piper opt-in), voice, rate, volume | `[c]` speaks the same test phrase through both engines back to back, so you can compare before switching |
| **Backend** | Which agent (`opencode`/`claude-code`/`codex`), `permission_mode`, `working_dir` | **Always set `working_dir`.** Unset, the agent inherits ConvoBox's own directory and can edit its source — there's a startup warning; don't ignore it |
| **Interaction** | Barge-in preset, resume word, pause phrases, `safeword.hard_stop_phrases`, approval phrase/timeout | Safewords live here too, not in their own tab — see [why](#one-tab-hides-a-real-detail-the-safeword-lives-under-interaction) below |
| **VAD** | Silero threshold, silence/speech-length gates, max utterance length | Tuning this silently retunes your safety controls — re-test your safeword after any change here |
| **Display** | Web UI bubble colors and names | The one section a plain browser refresh picks up live — nothing else needs a restart |

Full field-by-field detail (every value, every tradeoff, every "not yet
live-validated, worth testing" caveat) lives in each field's own help text —
select it in the TUI, or hover it in the web modal.

---

## One tab hides a real detail: the safeword lives under Interaction

`safeword.hard_stop_phrases` is its own top-level section in `convobox.yaml`
and its own Pydantic model in code — but in both settings UIs it's grouped
into the **Interaction** tab, deliberately. The reasoning: hard-stop phrases,
the pause/resume words, and the barge-in preset are all answers to the same
question — *what makes ConvoBox stop talking* — so splitting them across two
tabs would hide how closely they interact. It's a display grouping only;
nothing about how the phrases are stored or checked changes.

---

## No "Advanced" section yet

A design doc (`docs/ADVANCED-SETTINGS-SCOPE.md`) scopes a future Advanced/
danger-zone section — moving `permission_mode: permissive` and a non-loopback
`web.bind_address` behind a red-highlighted warning + confirmation step, plus
a genuinely new `web.artifact_browse_enabled` field for browsing the working
directory beyond tool-referenced files. **None of that is built yet** — today
every field, including `permissive`, sits in its section at the same visual
weight as everything else. Read the field's own warning text in
[Home → Safety model](Home#safety-model) before setting it, since the UI
itself doesn't yet flag it as different.

---

## Before you trust a value live

- **Test before you rely on it.** `[t]` in either UI runs a real probe —
  record-and-playback for audio devices, a live transcribe for STT, a spoken
  sample for TTS, a connection check for the backend. An incompatible
  pairing (e.g. `bfloat16` needing `cuda`) fails clearly here, not silently
  mid-session.
- **Verify any custom safety phrase against your own voice**, not just a
  synthesized round-trip: `scripts/roundtrip_smoketest.py`. The shipped
  defaults (`resume listening`, `stop stop stop`, `abort abort abort`) are
  the current defaults specifically *because* they measured best in live
  testing — a single short word or an uncommon proper noun is a bad bet even
  when it "should" be distinctive. See
  [docs/TROUBLESHOOTING.md](https://github.com/LegionForge/convobox/blob/main/docs/TROUBLESHOOTING.md).
- **A wrong fixed `aec_delay_ms` is the #1 cause of weak echo suppression** —
  leave it unset unless you've measured a specific value for your exact
  hardware.

---

*Wiki pages: [Home](Home) · [Quickstart](Quickstart) · [Architecture](Architecture) ·
[Getting Started](Getting-Started) · [Settings](Settings) ·
[Acknowledgements](Acknowledgements) · [Related Projects](Related-Projects)*
