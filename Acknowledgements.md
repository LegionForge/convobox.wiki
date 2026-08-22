# Acknowledgements

ConvoBox stands on other people's code, models, research, and design
patterns. This page is the short, wiki-native version; the authoritative,
kept-current source is
[CREDITS.md](https://github.com/LegionForge/convobox/blob/main/CREDITS.md),
and the rigorous per-package license analysis (including the Piper GPL
question) lives in
[DEPENDENCY_LICENSE_AUDIT.md](https://github.com/LegionForge/convobox/blob/main/DEPENDENCY_LICENSE_AUDIT.md).

ConvoBox itself is **MIT-licensed** — © 2026 JP Cruz / LegionForge.

---

## Core pipeline dependencies

| Project | Role | License |
|---|---|---|
| [sounddevice](https://python-sounddevice.readthedocs.io/) / [PortAudio](http://www.portaudio.com/) | Audio capture & playback | MIT |
| [Silero VAD](https://github.com/snakers4/silero-vad) | Voice-activity detection | MIT |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) / [CTranslate2](https://github.com/OpenNMT/CTranslate2) | Speech-to-text | MIT |
| [Kokoro](https://github.com/hexgrad/kokoro) (`kokoro-onnx`) | Text-to-speech, **default engine** | MIT wrapper, Apache-2.0 weights |
| [Piper](https://github.com/rhasspy/piper) | Text-to-speech, opt-in `[piper]` extra | GPL-3.0-or-later |
| [aec-audio-processing](https://pypi.org/project/aec-audio-processing/) (WebRTC APM/AEC3) | Echo cancellation, opt-in `[aec]` extra | BSD-3 |
| [FastAPI](https://fastapi.tiangolo.com/) / [Uvicorn](https://www.uvicorn.org/) | Web UI server, opt-in `[web]` extra | MIT / BSD-3 |

Full table, including NumPy, Pydantic, PyYAML, httpx, the MCP Python SDK,
and Matplotlib: [CREDITS.md](https://github.com/LegionForge/convobox/blob/main/CREDITS.md).

**Why Piper is opt-in and Kokoro is the default:** Piper is GPL-3.0, which
would obligate any project depending on it by default. Kokoro's wrapper is
MIT and its model weights are Apache-2.0 — both permissive — so it's the
default install stays cleanly MIT end to end. Piper remains available as an
explicit choice (`--extra piper`) for anyone who wants it anyway.

## Models and voices

- **Whisper** — OpenAI (MIT), run via SYSTRAN's CTranslate2 conversions.
- **Silero VAD model** — [Silero Team](https://github.com/snakers4/silero-vad) (MIT).
- **Kokoro voices** (54 bundled) — Apache-2.0.
- **Piper voices** — each carries its own license; check the individual
  voice's model card before redistributing.

## Research and design foundations

ConvoBox's turn-taking, barge-in, backchannel, and interrupt design draws on
published conversation-analysis and spoken-dialogue research, not invention
from scratch: Sacks/Schegloff/Jefferson on turn-taking, Ward & Tsukahara on
backchannels, Stivers et al. on turn timing, Skantze's Voice Activity
Projection work, and Grice's cooperative principle. The specific finding
adopted from each is catalogued in
[docs/CONVERSATION-DESIGN-REFERENCES.md](https://github.com/LegionForge/convobox/blob/main/docs/CONVERSATION-DESIGN-REFERENCES.md).

## Interaction-design influences

ConvoBox deliberately mirrors patterns users already know rather than
inventing new mental models:

- **Amazon Alexa / Google Home** — wake-word-gated interruption, the model
  behind the `push-word` trigger.
- **Siri** — on-device, close-talk interaction.
- **ChatGPT Advanced Voice / Gemini Live / OpenAI Realtime API** — VAD-gated
  barge-in and response truncation, the model behind the `natural` trigger.
- **[OpenLive](https://github.com/katipally/openlive)** (katipally, MIT) —
  its use of the [Agent Client Protocol](https://agentclientprotocol.com)
  to drive multiple coding agents through one client implementation
  directly inspired ConvoBox's own plan to pursue ACP as a standard
  backend-adapter protocol (see
  [docs/ROADMAP.md](https://github.com/LegionForge/convobox/blob/main/docs/ROADMAP.md)).

These are interaction-design influences only — no code or assets from any
of them are used.

## Development

Built by JP Cruz ([LegionForge](https://legionforge.org)). Portions of the
implementation, research synthesis, and design iteration were developed
with AI assistance (Claude Code, and others per commit) — see the
`Co-Authored-By` trailers in git history and
[docs/AI-ATTRIBUTION.md](https://github.com/LegionForge/convobox/blob/main/docs/AI-ATTRIBUTION.md)
for the repo-wide attribution convention.

---

*Wiki pages: [Home](Home) · [Quickstart](Quickstart) · [Architecture](Architecture) ·
[Getting Started](Getting-Started) · [Settings](Settings) ·
[Acknowledgements](Acknowledgements) ·
[Related Projects](Related-Projects)*
