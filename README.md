<p align="center">
  <img src="docs/assets/banner-hero.png" alt="colorful — OpenRouter CLI" width="100%">
</p>

<p align="center">
  <a href="#preview">Preview</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#usage">Usage</a> ·
  <a href="#built-in-models">Models</a> ·
  <a href="#palette">Palette</a>
</p>

---

## Preview

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/assets/screenshot-help.png" alt="colorful CLI help output in Kitty">
      <p align="center"><sub><code>colorful -h</code></sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/assets/screenshot-models.png" alt="colorful CLI model presets in Kitty">
      <p align="center"><sub><code>colorful --list-models</code></sub></p>
    </td>
  </tr>
</table>

## What it does

- **Interactive chat REPL (`colorful`):** renders Markdown responses with `rich`, tracks per-turn token usage (`↑prompt ↓completion`), supports readline editing, and auto-saves conversations as JSON under `~/.local/share/colorful/chats/`.
- **Image-to-image editing (`colorful -i <file> -p "<prompt>"`):** sends the source image as a base64 reference to OpenRouter `/api/v1/images`, prints generation cost, writes the output PNG, and displays it inline via `kitty +kitten icat` (falls back gracefully when Kitty is unavailable or `--no-display` is passed).
- **Live web search & context control:** toggle OpenRouter `openrouter:web_search` mid-chat with `/web`, trim long histories with `/trim`, inspect token estimates with `/tokens`, or switch models on the fly with `/model <slug>`.

## Installation

Requires **Python 3.9+** and an [OpenRouter API key](https://openrouter.ai/keys). Optional: [Kitty](https://sw.kovidgoyal.net/kitty/) for inline image previews.

```bash
git clone https://github.com/fernandorodriguezrada/colorful.git
cd colorful
python3 install.py
```

`install.py` creates a local `venv/`, installs dependencies (`requests`, `Pillow`, `python-dotenv`, `rich`), prompts for your API key to populate `.env`, and registers the `colorful` command in your shell (`~/.bashrc` / `~/.zshrc` on Linux/macOS, or `~/.local/bin/colorful.bat` on Windows).

## Usage

### Chat & single-shot prompts

```bash
colorful                                   # start interactive chat
colorful -p "explain Raft consensus"       # one-shot prompt
colorful -m deepseek/deepseek-v4-flash     # override text model
```

### Image editing

```bash
colorful -i photo.jpg -p "watercolor study"
colorful -i photo.jpg -p "noir lighting" -m openai/gpt-image-1-mini -o out.png
colorful -i photo.jpg -p "remove background" --no-display
```

### Configuration & diagnostics

```bash
colorful --list-models
colorful --list-text-models
colorful --set-default-model bytedance-seed/seedream-4.5
colorful --set-default-text-model google/gemma-4-31b-it:free
colorful --set-output-dir ~/Pictures/colorful
colorful --diagnose
```

### Interactive chat commands

| Command | Action |
| :--- | :--- |
| `/chats` | List the 10 most recent saved conversations and load one by number |
| `/new` | Start a fresh conversation |
| `/model [slug]` | Show or switch the active text model mid-chat |
| `/web [query]` | Toggle OpenRouter web search or run a one-off web query |
| `/trim` | Keep only the last 5 exchanges (10 messages) |
| `/tokens` | Show estimated token usage for the current session |
| `/exit`, `/quit` | Leave the REPL |

## Built-in models

| Type | Model slug | Name | Indicative cost |
| :--- | :--- | :--- | :--- |
| Image | `bytedance-seed/seedream-4.5` | Seedream 4.5 | `$0.04/img` |
| Image | `openai/gpt-image-1-mini` | GPT Image 1 Mini | `~$0.013/img` |
| Image | `google/gemini-3.1-flash-lite-image` | Nano Banana 2 Lite | `~$0.001–0.034/img` |
| Image | `black-forest-labs/flux.2-klein-4b` | FLUX.2 Klein 4B | `~$0.014/img` |
| Text | `google/gemma-4-26b-a4b-it:free` | Gemma 4 26B | `free` |
| Text | `google/gemma-4-31b-it:free` | Gemma 4 31B | `free` |
| Text | `deepseek/deepseek-v4-flash` | DeepSeek V4 Flash | `paid` |

## Environment variables (`.env`)

| Variable | Description |
| :--- | :--- |
| `OPENROUTER_API_KEY` | Required API key for OpenRouter |
| `COLORFUL_DEFAULT_MODEL` | Default image model slug |
| `COLORFUL_DEFAULT_TEXT_MODEL` | Default text/chat model slug |
| `COLORFUL_OUTPUT_DIR` | Default output folder for generated PNGs |

## Palette

<p align="center">
  <img src="docs/assets/palette.png" alt="colorful 24-bit pastel ANSI palette" width="100%">
</p>
