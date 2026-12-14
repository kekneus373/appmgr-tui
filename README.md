# appmgr — a TUI for managing AppImages on NixOS

A small bash + [whiptail](https://en.wikipedia.org/wiki/Whiptail) TUI for the folder where you collect `.AppImage` downloads. Apps are launched through `appimage-run` (standard practice on NixOS), so files never need the executable bit to run — and you can revoke it for extra hardening.

Inspired, aesthetically at least, by Slackware's `pkgtool`:

<img src="docs/Screenshot_20261214_183611.png" width="720">

<details><summary><sup>ASCII representation</sup></summary><code>
┌─────────────────┤ Installed AppImages ├─────────────────┐
│ 2 file(s) · 2 app(s) — pick an app to expand versions      │
│                                                            │
│     0    artcraft-launcher  (1 version)                    │
│     1    filmcraft  (1 version)                            │
│     QUIT  Exit appmgr                                      │
└───────────────────────────────────────────────────────┘
</code></details>

## Features

- **Grouped view**: all downloaded versions of an app are listed under one entry (regardless of version), newest first
- **Run** in the foreground (shows exit status) or detached in the background
- **File info**: size, permissions, modification time, resolved path
- **Rename** files without leaving the TUI
- **Toggle the executable bit** — recommended off for AppImages launched via `appimage-run`
- **Delete** with confirmation
- Cancel/Esc behaves sanely everywhere (backs out of dialogs, never loses your place in the list)

### Screenshots

| App: FilmCraft group | Version actions |
|:---:|:---:|
| ![](docs/Screenshot_20261214_183611.png) | ![](docs/Screenshot_20261214_183615.png) |

| File info |
|:---:|
| ![](docs/Screenshot_20261214_183626.png) |

## Requirements

- bash ≥ 4 (uses associative arrays, `mapfile`)
- `whiptail` (NixOS package: `newt`) — `dialog` works as a fallback
- `appimage-run` in PATH (warning is shown if missing)

For a quick test without touching your system profile:

```bash
nix-shell -p newt appimage-run
```

## Install

Copy the script anywhere in your PATH, e.g.:

```bash
install -m755 appmgr ~/.local/bin/
```

## Usage

```bash
appmgr                # manages ~/Applications
appmgr ~/Downloads    # or any directory as an argument
```

Configuration via environment variables:

| Variable       | Default          | Purpose                    |
|---------------|------------------|----------------------------|
| `APPMGR_DIR`  | `~/Applications` | Directory to scan          |
| `APPMGR_RUNNER` | `appimage-run` | Command used to launch files |

Apps are always launched as `$APPMGR_RUNNER <file>`, e.g.:

```bash
appimage-run artcraft-launcher-0.20.9-linux-x86_64.AppImage
```

### Version parsing

File names are parsed heuristically: known platform/architecture suffixes (`-linux`, `-x86_64`, `-amd64`, …) are stripped, then a trailing `-<version>` token is treated as the version (`artcraft-launcher-0.20.9-linux-x86_64` → app `artcraft-launcher`, version `0.20.9`). Unparseable names still appear, labeled `v(unknown)`.

> **Note on `appimage-run` and `+x`**: `appimage-run` normally mounts the AppImage via FUSE without executing the file directly, so the executable bit can stay off. If your particular setup (e.g. `--no-fuse` paths) executes the file, use the built-in toggle to restore `+x`.

## Development notes

See [docs/DEV_NOTES.md](docs/DEV_NOTES.md) for design decisions, architecture, and the (instructive) debugging trail from development.

## License

[MIT](LICENSE)
