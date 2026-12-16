# ARIA for macOS — AI Agent that drives your Mac

A local AI agent that controls your Mac like a human would. It reads the screen,
clicks, types, launches apps, reads files, sends messages, runs shell commands —
and asks for confirmation before doing anything that can't be undone.

**macOS only.** This build runs natively on the Mac — there is no Termux, no
Android, no ADB, no root. Everything is done through macOS's own tools:
`osascript` / System Events, `cliclick`, `screencapture`, `say`, `pbcopy`,
`mdfind`, Vision OCR and the Accessibility API.


## Installation

```bash
git clone https://github.com/aycodewith-tech/arils-mac.git
cd arils-mac

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt   # or: pip install requests

# Optional extras
pip install aiohttp beautifulsoup4 playwright
playwright install chromium
```

```
app.py        entry point, web UI, HTTP server
brain.py      prompts, memory, providers, agent loop, subagents
tools.py      macOS tool implementations, plugins, MCP, storage
voice.py      speech-to-text, text-to-speech, voice-only summarising
README.md     this file
```

Run it: `python3 app.py` and open <http://127.0.0.1:8791>.

---

## Requirements

- **macOS 11 (Big Sur) or newer** — Intel or Apple Silicon.
- **Python 3.8+**
- Optional CLI helper: `brew install cliclick` — mouse/keyboard driver used by
  `tap`, `swipe`, `type_text`, `press_key` and `click_element`.

### macOS permissions (needed for full control)

Open **System Settings → Privacy & Security** and grant:

| Permission | What it unlocks |
| --- | --- |
| **Accessibility** | `tap`, `type_text`, `press_key`, `click_element`, `ui_dump`, window/app control |
| **Screen Recording** | `screenshot`, `see_screen`, `read_screen` (OCR) |
| **Automation** | the first AppleScript call prompts you — click OK |

The web UI shows a badge (`Accessibility ✓` / `Permissions →`). Click the
device bar or the **Permissions →** button to re-check.

---

## Running

```sh
python3 app.py                    # web UI, opens the browser
python3 app.py --port 8791        # pick a port
python3 app.py --no-browser       # don't open the browser
python3 app.py --headless --input "list the files in ~/Downloads"
python3 app.py --selftest         # offline self-test, no API key needed
```

Flags: `--port`, `--no-browser`, `--no-shortcut`, `--headless --agent <name>
--input "..."`, `--selftest`.

---

## What it can do on macOS

| Area | Tools | macOS implementation |
| --- | --- | --- |
| Shell | `shell` | `/bin/zsh -lc` — the user's real PATH |
| Screen | `screenshot`, `see_screen`, `read_screen`, `screen_size` | `screencapture` + native Vision OCR |
| Screen tree | `ui_dump`, `find_element`, `click_text`, `click_element`, `wait_for_element` | System Events accessibility tree |
| Input | `tap`, `swipe`, `scroll`, `long_press`, `type_text`, `press_key` | `cliclick` + System Events |
| Apps | `launch_app`, `list_apps`, `force_stop`, `install_app`, `uninstall_app`, `clear_app_data` | `open -a`, `/Applications`, `installer`, `rm` |
| Files | `list_dir`, `read_file`, `write_file`, `search_files` | Python + glob |
| Comms | `send_sms`, `send_whatsapp`, `send_email`, `call_number`, `share_text` | `sms:` / `whatsapp://` / `mailto:` / `tel:` deep links, `pbcopy` |
| System | `volume_set`, `wifi_toggle`, `reboot`, `lock_screen`, `wake_screen` | `osascript`, `networksetup`, `caffeinate` |
| Clipboard | `clipboard_get`, `clipboard_set` | `pbpaste` / `pbcopy` |
| Notify | `notify`, `toast` | `osascript display notification` |
| Speech | `tts_speak` | `say` |
| Info | `device_info`, `battery_status`, `wifi_status` | `sw_vers`, `sysctl`, `pmset`, `networksetup` |

### Tools that are NOT available on macOS (honest no-ops)

These existed in the Android build and have no macOS equivalent; calling them
returns a clear message instead of pretending:

`unlock_screen` (can't script the login password), `brightness_set` (no public
CLI), `airplane_toggle` (mapped to Wi-Fi power), `vibrate` (no hardware), plus
the deleted ADB/root/Android-only endpoints (`/api/pair`, `/api/connect` now
return an explanatory error).

---

## Features

- **AI BRAIN IMPROVEMENTS** — learns successful tool sequences and reuses them.
- **File attachments** — attach files; the agent can read or view them.
- **Plugins / MCP** — import, edit, delete plugins; add MCP servers; a README
  icon in the Plugins tab explains how to build plugins.
- **Subagents** — in long-term mode the agent can spawn subagents with their own
  context windows (sequentially or in parallel).
- **Adaptive thinking & effort controls** — auto / low / medium / high.
- **Interactive visualizations & app connectors** — charts, mermaid diagrams,
  inline HTML widgets, built-in mini-apps.
- **Continue button** — resume a run that was cut off.
- **Voice** — speech-to-text, text-to-speech, language picker, and voice-only
  summarising of long replies.
- **Round limits** — normal and long-term max rounds in Settings.

---

## Data

Settings, sessions, learnings, plugins and attachments live in `~/.aria/`
(shared with the Android build):

```
~/.aria/settings.json     ~/.aria/sessions.json    ~/.aria/learnings.json
~/.aria/plugins/          ~/.aria/attachments/     ~/.aria/mcp_servers.json
```

---

## Known limits

- **Permissions are required** — without Accessibility, input and window tools
  return a permission error; without Screen Recording, screenshots fail.
- **No brightness CLI** — `brightness_set` is a no-op on macOS.
- **`unlock_screen` cannot work** — macOS won't let a script type the login
  password.
- **`cliclick` is required** for precise mouse input; without it the agent falls
  back to System Events clicks where it can.
- **Not everything is scriptable** — some apps block AppleScript/Accessibility;
  the agent reports what failed rather than guessing.

## Licence

MIT
