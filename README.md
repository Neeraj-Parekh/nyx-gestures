# nyx-gestures

Touchpad gestures for GNOME on Wayland: multi-finger swipes and pinches that tile windows, switch workspaces, toggle fullscreen, show the desktop and take screenshots.

## Overview

GNOME's built-in touchpad gestures cover only a few actions. nyx-gestures maps three- and four-finger swipes and pinches to window-management actions by turning each gesture into the matching GNOME keyboard shortcut. It does not patch any system binary and adds no package-manager hooks.

The recommended setup has two parts:

- **Daemon** (`libinput-gestures` + `nyx-keyd`): `libinput-gestures` reads the touchpad through libinput and runs `nyx-key` for each gesture. `nyx-keyd` keeps one libei session open through the XDG RemoteDesktop portal and injects real GNOME key chords, so every gesture action works without touching GNOME Shell internals. On X11, `nyx-key` uses `xdotool` instead.
- **Suppressor** (`nyx-native-suppress@nyx.local`): a small GNOME Shell extension that disables only GNOME's own native swipe trackers, so they do not fire at the same time as the daemon. It handles no gestures and injects no keys, and it restores the trackers when disabled.

Both are needed because GNOME's native `SwipeTracker` and `libinput-gestures` see the same physical gesture: the suppressor removes the native half and the daemon performs the action.

An experimental extension-only backend in `extension/` (pure GJS, using `Clutter.Event.get_gesture_motion_delta`, GNOME 45 and later) is kept for reference and testing. It is not installed by default.

## Gesture map

| Gesture | Action | Key chord / command |
|---|---|---|
| 3-finger swipe left / right | Tile window to the left / right half | `super+Left` / `super+Right` |
| 3-finger swipe up | App switcher | `super+Tab` |
| 3-finger swipe down | Interactive resize (arrow keys, Esc to cancel) | `alt+F8` |
| 4-finger swipe left / right | Switch workspace | `super+alt+Right` / `super+alt+Left` |
| 4-finger swipe up | Toggle fullscreen | `alt+F9` |
| 4-finger swipe down | Show desktop | `alt+F12` |
| 3-finger pinch out | Screenshot to file and clipboard | `nyshot full` |
| 3-finger pinch in | Close window | `alt+F4` |
| 4-finger pinch out | Screenshot picker | `nyshot gui` |
| 4-finger pinch in | Show desktop | `alt+F12` |

The mapping lives in [`libinput-gestures.conf`](libinput-gestures.conf). `nyx-gestures-setup` assigns each chord to exactly one GNOME action and fails loudly if a chord is claimed twice.

### Keyboard shortcuts (no gesture needed)

| Chord | Action |
|---|---|
| `super+shift+Left` / `super+shift+Right` | Tile focused window to the left / right half |
| `super+shift+Up` | Move focused window to the previous workspace |
| `super+shift+Down` | Move focused window to the next workspace |

The suppressor extension applies these bindings in `enable()` and restores the old values in `disable()`. `nyx-gestures-setup` sets the same values for daemon-only installs; keep the two in sync.

GNOME 50 note: the Up/Down chords are bound to the horizontal actions (`move-to-workspace-right` / `-left`). With dynamic workspaces in a horizontal layout, GNOME silently ignores vertical moves, so binding `-up`/`-down` would do nothing.

## Requirements

- GNOME on Wayland (the daemon also works on X11 via `xdotool`)
- `libinput-gestures` (TODO: confirm whether `install.sh` installs it or it must be installed first; the script currently only checks for it and installs its systemd unit)
- Python 3 with `python-evdev` and `python-libei` (the installer puts them in a private venv under `/usr/local/lib/nyx-gestures` when they are missing)
- Root access for files under `/usr/local`; the suppressor installs per user
- A touchpad that reports at least four contacts, for four-finger gestures

The suppressor's `metadata.json` declares GNOME Shell 50, the version it was verified on. The installer widens the installed copy to the running GNOME major version.

## Install

```bash
./install.sh
```

This installs the daemon and the suppressor, the `libinput-gestures` and `nyx-keyd` systemd user units, `~/.config/libinput-gestures.conf`, and the GNOME keybindings. Log out and back in once afterwards so GNOME Shell loads the suppressor.

Other options:

```bash
./install.sh --status      # what is installed and running
./install.sh --doctor      # read-only diagnosis of "my gesture does nothing"
./install.sh --uninstall   # remove everything the script installed
./install.sh --help
```

`--backend=daemon` is the same as the default. `--backend=ext` is a deprecated alias that installs the same daemon + suppressor combination with a warning.

## Troubleshooting

- Platform report: `./lib/nyx-preflight.sh` (or `--json` for machine-readable output).
- Logs: `~/.local/state/nyx-gestures/nyx.log` (rotated at 256 KiB). Raise the level with `gsettings set org.gnome.shell.extensions.nyx-gestures level debug`.
- Injector log: `journalctl --user -u nyx-keyd`. After four consecutive session failures `nyx-keyd` exits so systemd restarts it with a fresh connection.
- If GNOME logs `Disable GNOME Shell extensions after failure`, it turns off all user extensions. Re-enable them with:

  ```bash
  gdbus call --session --dest org.gnome.Shell --object-path /org/gnome/Shell \
    --method org.freedesktop.DBus.Properties.Set \
    org.gnome.Shell.Extensions UserExtensionsEnabled '<true>'
  ```

## Repository structure

```text
.
├── daemon/                  # nyx-key, nyx-keyd (libei injector), nyshot, interpreter resolver
├── suppressor/              # GNOME Shell extension that disables native swipe trackers
├── extension/               # Experimental extension-only backend (not installed by default)
├── lib/                     # Shared shell helpers: logging, platform preflight
├── schemas/                 # GSettings schema (log level)
├── units/                   # systemd user units for libinput-gestures and nyx-keyd
├── dev/                     # Test harnesses, probes and a uinput gesture synthesiser (not shipped)
├── libinput-gestures.conf   # Gesture-to-chord mapping
├── nyx-gestures-setup       # Applies the GNOME keybindings the chords rely on
├── install.sh               # Installer, status, doctor, uninstall
├── build-package.sh         # Builds the distributable tarball (runtime files only)
├── build-extension.sh       # Builds the extension ZIP for the experimental backend
├── lint.sh, eslint.config.mjs
└── testrig.sh               # Isolated headless GNOME Shell test rig
```

## Development

Tests run from the working tree and are not shipped in the tarball:

```bash
node dev/decisiontest.js libinput-gestures.conf   # gesture map vs daemon config, no GNOME needed
./testrig.sh                                      # isolated headless GNOME Shell gates
./lint.sh                                         # ESLint gate for the extension
./lib/nyx-preflight.sh
```

Build:

```bash
./build-package.sh [output-dir]     # dist/nyx-gestures-<date>.tar.gz
./build-extension.sh [output-dir]   # extension ZIP for the experimental backend
```

CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) runs the decision test, Python, shell and JavaScript syntax checks, a suppressor regression guard, and checks that the built tarball contains the suppressor.

## Status

Version 2.1.0 (see [`VERSION`](VERSION)); last updated November 2026. Verified on GNOME 50.

## Contributing

Issues and pull requests are welcome. Please run the decision test and `./lint.sh` before opening a pull request.

## Licence

GNU General Public License, version 3 or later. See [LICENSE](LICENSE). TODO: confirm; the previous README said MIT, and `LICENSE` holds only the GPL notice, not the full licence text.

## Acknowledgements

Gesture detection uses [libinput-gestures](https://github.com/bulletmark/libinput-gestures).
