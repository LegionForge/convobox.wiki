# Quickstart

The fastest path from clone to a spoken reply. For the *decisions* behind
each step (which extras, which permission mode, headphones vs. speakers),
see [Getting Started](Getting-Started). For the full annotated walkthrough,
see [docs/QUICKSTART.md](https://github.com/LegionForge/convobox/blob/main/docs/QUICKSTART.md).

**Requires:** Python 3.12+, git, and a coding-agent CLI (`claude`, `codex`,
or `opencode serve`) that already runs standalone in your terminal.

---

## 1. Clone and install

```bash
git clone https://github.com/LegionForge/convobox
cd convobox
uv sync                                # or: pip install -e .
cp convobox.example.yaml convobox.yaml
```

A plain `uv sync` stays cleanly MIT-licensed. Nothing is downloaded outside
this folder — no services, no daemons, no registry entries. Speech models
(faster-whisper for STT, Kokoro for TTS) fetch on first actual use, not at
install time.

## 2. Prove the pipeline, no microphone needed

```bash
python scripts/run_convobox.py --text "Reply with one short sentence: it works."
```

If you hear a spoken reply, backend → TTS → speakers all work. Do this
*before* touching a real microphone — it isolates pipeline problems from
mic/room problems.

## 3. Pick your audio device

```bash
python scripts/audio_devices.py
```

On Windows, prefer an **MME** output device — WASAPI is known to play
speech an octave too high on some setups (the "static chipmunk" issue, see
[docs/TROUBLESHOOTING.md](https://github.com/LegionForge/convobox/blob/main/docs/TROUBLESHOOTING.md)).

## 4. Set your permission mode and working directory

Edit `convobox.yaml`:

```yaml
backend:
  command: claude          # or: codex, opencode
  permission_mode: plan    # read-only until you're ready for more
  working_dir: /path/to/the/project/you/want/the/agent/working/on
```

**Always set `working_dir`.** Left unset, the agent runs in ConvoBox's own
directory and can edit its source — ConvoBox warns about this at startup.
`plan` is the safe default: read, explore, explain, no edits or commands.
See [Getting Started → Decision 5](Getting-Started#decision-5-how-much-the-agent-may-do)
and the [Home page's safety model](Home#safety-model) for the full picture,
including the per-backend `permission_mode` mapping.

## 5. Talk to it

```bash
python scripts/run_convobox.py
```

Speak normally. Say `stop stop stop` at any time to hard-stop the current
turn, or `stop listening` / `resume listening` to pause and resume. Both are
the current, most STT-reliable default phrases — see
[Home → the spoken escalation ladder](Home#2-the-spoken-escalation-ladder)
for the full list and why some earlier defaults were replaced.

---

## If something doesn't work

1. [docs/TROUBLESHOOTING.md](https://github.com/LegionForge/convobox/blob/main/docs/TROUBLESHOOTING.md)
2. [docs/KNOWN-ISSUES.md](https://github.com/LegionForge/convobox/blob/main/docs/KNOWN-ISSUES.md) —
   organized by section (Safety-critical, Stability, Speech pipeline,
   Platform, Backend integration, Web UI, Cosmetic)
3. [GitHub issues](https://github.com/LegionForge/convobox/issues)

---

*Wiki pages: [Home](Home) · [Quickstart](Quickstart) · [Architecture](Architecture) ·
[Getting Started](Getting-Started) · [Settings](Settings) ·
[Acknowledgements](Acknowledgements) ·
[Related Projects](Related-Projects)*
