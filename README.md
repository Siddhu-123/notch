<a id="readme-top"></a>

<div align="center">

<h1>Notch</h1>

<p><b>A native macOS menu-bar utility that turns the top-centre notch into an animated control surface for music, calendar, files, system controls and local tools.</b><br/>
A borderless panel on the active display, fed by a bundled XPC helper, a Core Audio process tap and a local Python agent bridge.</p>

<p>
  <a href="#features">Features</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#how-it-works">How it works</a>
</p>

<p>
  <img src="https://img.shields.io/badge/Swift-F05138?logo=swift&logoColor=white" alt="Swift" />
  <img src="https://img.shields.io/badge/macOS-15.5%2B-000000?logo=apple&logoColor=white" alt="macOS 15.5 and later" />
  <img src="https://img.shields.io/badge/license-GPL--3.0-blue" alt="License GPL-3.0" />
  <img src="https://img.shields.io/badge/status-prototype-orange" alt="Status prototype" />
</p>

</div>

Inspired by [Boring Notch](https://github.com/TheBoredTeam/boring.notch).

## Highlights

- **Privileges kept out of the UI.** A bundled `NotchSystemHelper` XPC service handles display brightness, media commands and other background features outside the sandboxed app process.
- **Agent activity without cloud services.** Hooks from Claude Code, Codex, Antigravity and OpenCode, plus Agent Hub job results, become small JSON files that the app watches for live bubbles.
- **Fail-open hook bridge.** The Python bridge exits 0 on any error with no output, so an agent falls back to its own permission UI instead of breaking.
- **Visualiser without recording.** An eight-band analyser reads a Core Audio process tap; it needs no screen-recording or microphone access.
- **Local-first privacy.** Clipboard history is text-only, off by default and never leaves the Mac; voice recognition runs on-device and keeps transcripts in memory unless saved.

## Features

### The panel

- Live activity panel: hover to expand, spring transitions, pin-open mode, follows the active display.
- Music: Apple Music and Spotify metadata, artwork, transport, seeking, volume, up-next, lyrics and a media-key guard.
- Calendar and Reminders with native permission prompts asked for only when the module is opened.
- File shelf with drag and drop, AirDrop, Finder reveal, text-only clipboard history (off by default), pinned snippets and bookmarked folders.
- On-demand camera mirror, plus system controls for volume, mute, brightness, battery, per-app sound mixer and headphone guard.
- Eight-band audio visualiser from a Core Audio process tap; no screen-recording or microphone access.

### Workspace and agents

- Workspace: focus timer, dashboard, on-device voice commands, call tools and a live coding-agent activity view fed by `AgentBridge/`.

### Tool rail and utilities

- Tool rail: window switcher and snapping, pointer tweaks, Caps Lock Hyper key, command bar, radial menu, capture/watch region, media conversion and maintenance tools.
- The lower rail offers four local utilities adapted from Vorssaint: scratchpad (autosaved notes), clean URL (manual tracking removal while preserving signed links), keep awake (30-minute or one-hour sessions, not overriding lid-close sleep) and system monitor (CPU load, estimated RAM, 30-reading CPU graph, sampling only while open).
- General Settings has a Utilities switch; turning it off removes those tools and stops their services while preserving the saved note.

## How it works

```mermaid
flowchart LR
  A["Agent hooks and Agent Hub jobs"] --> B["Python hook bridge"]
  B --> C["JSON files in ~/.notch-agents"]
  C --> D["AgentMonitor in the Swift app"]
  D --> E["Live bubbles in the notch panel"]
  F["Music and system modules"] --> G["NotchSystemHelper XPC service"]
  G --> H["Media and display controls"]
  I["Core Audio process tap"] --> J["Eight band visualiser"]
  J --> E
```

The app runs as an accessory with a menu-bar item and a borderless panel on the active display; a hover or pin gesture expands it with spring transitions. Feature modules in `notch/Wave7/` cover music, calendar, the file shelf, the mirror and system controls, while privileged work crosses an XPC boundary to `NotchSystemHelper`. On the agent side, `install.py` wires hooks into the four coding agents, and the bridge writes session, request and response JSON under `~/.notch-agents/`; the app reads those files together with Agent Hub job results and answers requests through response files. Agent Hub itself needs no installation and is read-only. Music and Spotify controls may ask for Automation permission on first use.

## Progress

| Area / Feature | Status | Notes |
|---|---|---|
| Panel shell, music, calendar, shelf, mirror and controls | ✅ Done | Described in the existing README and implemented in `notch/` |
| Wave 7 feature modules, tool rail and local utilities | ✅ Done | Scratchpad, clean URL, keep awake, system monitor and settings switch |
| Agent bridge and live agent bubbles | ✅ Done | `AgentBridge/` reports Claude, Codex, Antigravity and OpenCode activity |
| XPC helper and unit/UI tests | ✅ Done | `NotchSystemHelper/`, `notchTests/`, `notchUITests/` |
| Layout recursion and negative view-size warnings | 🚧 In progress | Still reproducible in Release builds |
| Moving the panel between two physical displays | 🚧 In progress | Not fully confirmed |
| Fullscreen detection | 🚧 In progress | Conservative window-based heuristic, not a Spaces query |
| Drag-and-drop file URL sandbox error (`-20`) | 🚧 In progress | Exact trigger unknown |
| Other upstream features | ⏳ Planned | Existing README notes several are not implemented |

## Quick start

Prerequisites:

- macOS 15.5 or later.
- Xcode 16 or later.

1. Clone the repo:

```bash
git clone https://github.com/Siddhu-123/notch.git
cd notch
```

2. Open `notch.xcodeproj` and run the `notch` scheme.

3. Or build from the command line:

```bash
xcodebuild -project notch.xcodeproj -scheme notch -configuration Debug build
```

4. If several Xcode versions are installed, set `DEVELOPER_DIR`, for example `DEVELOPER_DIR=/Applications/Xcode-beta.app/Contents/Developer`.

5. The signing team belongs to the author. Change it under **Signing & Capabilities**, or build with `CODE_SIGNING_ALLOWED=NO`.

`create_dmg.sh` is a symlink to a packaging script for a Release build. The app runs as an accessory with a menu-bar item and a borderless panel; Music/Spotify controls may ask for Automation permission on first use. Some tools use the bundled `NotchSystemHelper` XPC service.

### Agent activity in the panel

1. Run `python3 AgentBridge/install.py` to install the hooks for Claude Code, Codex, Antigravity and OpenCode. It is idempotent and backs up every file it edits.
2. `python3 AgentBridge/install.py status` shows what is installed; `uninstall` removes only Notch's entries.
3. The bridge writes session, request and response JSON under `~/.notch-agents/`; the app reads those files and the Agent Hub job results.

<details>
<summary><b>Project structure</b></summary>

```
.
├── notch/                # SwiftUI app source; Wave7/ holds feature modules
├── NotchSystemHelper/    # XPC helper for privileged and background features
├── AgentBridge/          # Python hook bridge, installer and tests
├── Vendor/               # MediaRemoteAdapter and third-party licence notices
├── notch.xcodeproj/      # Xcode project with app, tests and helper targets
├── notchTests/           # Unit tests
├── notchUITests/         # UI tests
├── create_dmg.sh         # Symlink to the DMG packaging script
└── LICENSE               # GPL-3.0
```

</details>

## Tech stack

| Layer | Technology |
|---|---|
| App | Swift 5 with SwiftUI and AppKit; macOS 15.5 deployment target |
| Project | Xcode project with `notch`, `notchTests`, `notchUITests` and `NotchSystemHelper` targets |
| Agents and audio | Python 3 agents hook bridge; Core Audio process tap for the visualiser |
| Localisation | English plus 12 translated locales in `Localizable.xcstrings` |

## Privacy

Clipboard monitoring stays off until enabled, keeps text only on this Mac and skips concealed and transient items. Voice recognition is on-device, starts only when you press Start, and keeps transcripts in memory unless you copy or save them. The bundled utilities need no network access.

## Configuration

- The expanded Island uses one continuous frame, three joined tiles per side, nine along the base, diagonal corner joints and a rounded central recess. Right-click the frame for Settings, Keep open and Collapse; double-click the inner bottom lip to close. The centre keeps Home, Shelf, Apps, Controls, Mirror and Workspace.

## Testing

`notchTests/` and `notchUITests/` cover feature modules, layout, platform settings and app launch. Run them from the `notch.xcodeproj` scheme in Xcode.

## Credits

Utilities adapted from [Vorssaint](https://github.com/vorssaint/vorssaint-utils) (GPL-3.0-or-later), commit `3c10e1bd30101499135fa5d7591f2d3c5af4cd17`. The music bridge uses MediaRemoteAdapter (BSD-3-Clause). Full notices are in [Vendor/THIRD_PARTY_LICENSES.md](Vendor/THIRD_PARTY_LICENSES.md).

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).

<p align="right"><a href="#readme-top">Back to top ↑</a></p>
