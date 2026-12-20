# J.A.R.V.I.S. Assistant

A collection of experiments and resources for building a local, Mac-oriented J.A.R.V.I.S.-style AI assistant.

The primary implementation is the `jarvis/` Python package. It provides a terminal interface, a Flask web HUD, local Ollama models, memory and notes, voice output, file tools, and optional computer-vision workflows.

## Contents

- `jarvis/` - terminal and web assistant implementation
- `J.A.R.V.I.S..pdf` - reference material
- `MarvelWiki_JARVIS.rtf` - persona and reference notes
- `Mediumarticle.pdf` - background article
- `MCU scripts/` - J.A.R.V.I.S. source scripts
- `differences.txt` - persona and design notes

## Quick Start

```bash
cd jarvis
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

ollama serve
ollama pull llama3.2

cd ..
python -m jarvis
```

For web access:

```bash
python -m jarvis.web.app
```

Then open `http://127.0.0.1:5000`.

See [`jarvis/README.md`](jarvis/README.md) for commands, configuration, architecture, and CLI options.

## Requirements

- macOS for the full set of system, clipboard, voice, music, and screen integrations
- Python 3.11 or newer
- Ollama with a locally installed model
