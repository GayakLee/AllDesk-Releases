# AllDesk

AllDesk is a compact Windows desktop utility for file search, multi-pane file
browsing, notes, find-in-files, and text diff.

## Download

Use the latest GitHub Release assets:

- `AllDesk-Setup-<version>.exe` for normal installation
- `AllDesk-Portable-<version>.zip` for portable use

The installer is recommended for daily use because it can install the
background indexer service.

## Features

- Fast local file search with live filtering
- Optional background indexer service
- Shell file icons and common file actions
- One-pane, two-pane, and four-pane explorer layouts
- Per-pane explorer tabs
- Local notes with draft recovery
- Folder-based find-in-files
- Side-by-side text diff
- Optional `Ctrl+Space`, `Ctrl+Space` hotkey helper for launching/focusing
  AllDesk
- English and Korean language resources

## Installation

Run `AllDesk-Setup-<version>.exe` and follow the installer.

The installer uses:

- Application name: `AllDesk`
- Publisher: `Gayak Lee`

If the startup hotkey option is enabled during installation, pressing
`Ctrl+Space` twice quickly launches AllDesk or focuses the running window.

Portable users can extract `AllDesk-Portable-<version>.zip` and run
`AllDesk.exe` directly.

## Local Data

Installed builds store data here:

- `%LOCALAPPDATA%\AllDesk\` for user settings, notes, drafts, and logs
- `%PROGRAMDATA%\AllDesk\` for shared index/service data

Portable builds store data next to the executable under `data\`.

## License

AllDesk is proprietary software.

Personal use and internal business use are allowed. Selling, reselling,
redistributing, sublicensing, bundling, or hosting AllDesk as part of another
product or service requires prior written permission from the publisher.

See `LICENSE.txt`.
