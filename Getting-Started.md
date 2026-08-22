# Getting Started

The repo's [docs/QUICKSTART.md](https://github.com/LegionForge/convobox/blob/main/docs/QUICKSTART.md)
is the step-by-step walkthrough and stays the source of truth. This page is
the **decision guide** that goes with it: the handful of choices you have to
make before ConvoBox behaves the way you want, and what happens if you get
each one wrong.

---

## Before you install

You need a coding-agent CLI you can already drive on its own. ConvoBox is a
frontend; it has nothing to say without a backend. If `claude`, `codex`, or
`opencode serve` doesn't work standalone in your terminal, fix that first —
otherwise you'll be debugging two systems at once.

You also need Python 3.12+ and git. Nothing installs outside the folder you
clone into — no services, no daemons, no registry entries.

```bash
git clone https://github.com/LegionForge/convobox
cd convobox
uv sync                                # or: pip install -e .
cp convobox.example.yaml convobox.yaml
```

Speech models are **not** downloaded at install time. faster-whisper (STT)
and Kokoro (TTS) fetch on first actual use.

---

## Decision 1: prove the pipeline before you touch a microphone

```bash
python scripts/run_convobox.py --text "Reply with one short sentence: it works."
```

If you hear a spoken reply, backend → TTS → speakers all work. Doing this
first means that when the mic misbehaves later, you already know the other
half of the pipeline is sound. Skipping it is the most common way to spend an
hour debugging the wrong layer.

---

## Decision 2: which optional extras

| Extra | Install when |
|---|---|
| *(none)* | You'll use headphones and don't need GPU STT — this is the common case |
| `--extra aec` | You want open speakers. Acoustic echo cancellation, Windows wheels; **builds from source on macOS** (no PyPI wheel) |
| `--extra cuda` | You have an NVIDIA GPU and want faster STT. ~1GB |
| `--extra web` | You want the browser companion view |
| `--extra piper` | You specifically want Piper TTS instead of the Kokoro default |
| `--extra dev` | You're contributing code |

On licensing: a plain `uv sync` stays cleanly MIT. Piper is GPL-3.0 and is
opt-in for exactly that reason.

---

## Decision 3: headphones or speakers

**Use headphones.** With headphones the assistant's voice never reaches the
mic, so self-barge-in is structurally impossible regardless of your room.

Open speakers work today but are the rough edge. If you go that way, install
the `aec` extra, and understand that under-cancelled echo can still be loud
enough for STT to transcribe — the room matters more than the hardware.

---

## Decision 4: your interrupt style

`interaction.interrupt_preset` is the knob that most changes how the system
*feels*:

| Preset | Speaking during a response… | Needs AEC/headphones? |
|---|---|---|
| `do-not-disturb` **(default)** | is dropped. Half-duplex, the safe default | No |
| `halt` | aborts the backend's turn, then drops your words | No |
| `patient` | lets it finish, then delivers your words | **Yes** |
| `conversational` | mutes the response and steers the backend now | **Yes** |
| `take-over` | aborts the turn and steers now | **Yes** |

Start at `do-not-disturb`. Move up only once you've confirmed echo handling
works in your actual room — the presets marked *Yes* will make the assistant
interrupt itself otherwise.

---

## Decision 5: how much the agent may do

This is the one with real consequences. `backend.permission_mode` defaults to
`plan` — read and explain only, no edits, no commands — because a headless
agent has no way to answer a permission prompt at runtime.

- Leave it at `plan` while you're learning the system.
- Move to `approve` to let it act with a spoken approval phrase gating each
  risky call. Pick a distinctive multi-word phrase; plain "yes" is
  deliberately rejected.
- Use `permissive` only in a context you'd trust an unsupervised agent with.
  Voice input can be misheard.

**Always set `backend.working_dir`.** Unset, the agent runs in ConvoBox's own
directory and can edit its source. You'll get a startup warning; don't ignore
it.

See the [Home page's safety model](Home#safety-model) for the full per-backend
mapping.

---

## Decision 6: your stop phrases

Configure these before your first real session, not after you need them.

- Keep `stop stop stop` as your primary safeword and `resume listening` as
  your resume phrase — both are the current defaults specifically because
  they're the most STT-robust measured. Two phrases that used to be defaults,
  `halt halt halt` and the bare word `Athena`, were dropped after live
  testing showed 4/5 and 3/5 round-trip transcription failure rates
  respectively — a single short word or an uncommon proper noun is a bad bet
  for a safety phrase, even when it "should" be distinctive.
- If you add your own, keep the tripled-word shape — that repetition is the
  anti-false-positive mechanism — and verify it round-trips through STT
  before trusting it.
- Consider setting `safeword.kill_phrase` (opt-in, unset by default) for the
  case where the backend process itself is wedged and the polite hard stop
  goes unanswered. It force-kills the process and **ends the session** — it
  does not resume.
- Re-test your safeword after any `vad.*` or `interaction.*` change. Tuning
  VAD silently tunes your safety control.

---

## When something doesn't work

1. [docs/TROUBLESHOOTING.md](https://github.com/LegionForge/convobox/blob/main/docs/TROUBLESHOOTING.md)
   — the common ones, including the WASAPI "static chipmunk" audio-output
   issue on Windows (mitigation: use an **MME** output device).
2. [docs/KNOWN-ISSUES.md](https://github.com/LegionForge/convobox/blob/main/docs/KNOWN-ISSUES.md)
   — diagnosed problems that are deliberately deferred, each with symptom,
   root cause, and workaround.
3. [GitHub issues](https://github.com/LegionForge/convobox/issues) — if it's
   in neither of the above.

Helper scripts worth knowing about: `scripts/audio_devices.py` (find and test
your device), `scripts/voice_picker_tui.py` (browse and audition voices),
`scripts/roundtrip_smoketest.py` (TTS → STT round-trip for any phrase — use
this to check a candidate safeword), and `scripts/settings_tui.py` (edit
`convobox.yaml` with validation).

---

*Wiki pages: [Home](Home) · [Quickstart](Quickstart) · [Architecture](Architecture) ·
[Getting Started](Getting-Started) · [Settings](Settings) ·
[Acknowledgements](Acknowledgements) · [Related Projects](Related-Projects)*
