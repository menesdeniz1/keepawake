# KeepAwake

A system-tray utility that keeps your computer from sleeping during the hours you choose, with an optional work/break timer (UpNow). Windows has an installer and in-app updates; Linux (X11) runs from source. The interface and installer are in Turkish. Built with Python and PySide6 (Qt), and packaged for Windows with PyInstaller and Inno Setup.

<p>
  <img src="docs/images/schedule.png" width="400" alt="KeepAwake settings: weekly schedule, idle threshold and power options">
  <img src="docs/images/upnow.png" width="400" alt="UpNow settings: work and break durations and reminder style">
</p>

## Features

- **Weekly schedule:** selected weekdays, start and end time, overnight ranges such as 22:00 to 02:00.
- **Sleep and display blocking** through the operating system, active only inside the schedule.
- **Idle-triggered mouse movement:** after an idle threshold, the pointer moves 1 px right and back, followed by a random cooldown.
- **Temporary pause** from the tray: 15 minutes, 1 hour or until midnight.
- **UpNow break timer** (off by default): work and break countdown, break reminders, snooze and extend, floating timer.
- **Updates (Windows):** checks for a new release, asks first, verifies SHA-256 and installs silently.

## Install on Windows

Download `KeepAwakeSetup-vX.Y.Z.exe` from the [latest release](https://github.com/menesdeniz1/keepawake/releases/latest) (x64). It installs for the current user without administrator rights, to `%LOCALAPPDATA%\Programs\KeepAwake`, and offers to start with Windows. The installer is not code-signed, so Windows SmartScreen may warn about it.

To remove it, use Windows Settings or the Start menu entry `KeepAwake Kaldır`. The uninstaller asks whether to delete your settings too.

## How it works

With default settings KeepAwake is active Monday to Friday, 08:30 to 17:30, and uses both methods below. Each can be turned off separately.

1. **Power request.** It asks the operating system not to sleep and not to turn off the display.
2. **Synthetic input.** When you have been idle for 4 minutes it moves the mouse by 1 px and back. This resets the system's idle timer, so the next movement comes only after another idle period; a random 70 to 110 second cooldown also applies. Anything that relies on that timer, such as automatic screen lock or presence status in other apps, can be affected. On a managed computer, check that your organisation allows this kind of tool.

| | Windows | Linux (X11) | macOS (untested) |
|---|---|---|---|
| Power request | `SetThreadExecutionState` | `systemd-inhibit` | `caffeinate` |
| Idle time | `GetLastInputInfo` | MIT-SCREEN-SAVER | Quartz |
| Mouse movement | `SendInput` | XTest | Quartz |
| Start at login | Registry `Run` key | XDG autostart file | LaunchAgent |
| Package | Installer | None, run from source | None, run from source |

On Linux, blocking sleep also requests the lid-switch inhibitor, so closing the laptop lid may not suspend the machine while the schedule is active. Keeping the screen on depends mainly on the mouse movement. Some desktops need an extension to show tray icons.

### UpNow break timer

The defaults are 50 minutes of work and 10 minutes of break, with 5-minute snooze and extend steps. UpNow runs whenever it is enabled, independently of the KeepAwake schedule, and counts clock time: stepping away does not reset the work countdown.

At the start of a break it shows either a notification with buttons (default) or an always-on-top window, plus an optional floating countdown. Keyboard or mouse input during a break counts as a violation; in window mode the reminder returns at most once every 60 seconds while you keep using the computer. You can snooze, extend or end the break. The mouse movement pauses during breaks, but the power request stays in effect.

## Settings

Change settings in the app and press `Kaydet` (Save). They are stored in:

- Windows: `%APPDATA%\KeepAwake\config.json`
- Linux and macOS: `$XDG_CONFIG_HOME/KeepAwake/config.json`, or `~/.config/KeepAwake/config.json`

The idle threshold, check interval, cooldown range, schedule, break durations, alert mode and automatic update check are all adjustable.

Closing the window leaves KeepAwake running in the tray. To quit, choose `Uygulamadan Çık` from the tray menu.

## Limitations

- The interface is available in Turkish only.
- On native Wayland sessions, idle detection and mouse movement do not work because they rely on X11. Sleep blocking through `systemd-inhibit` does not depend on X11.
- The macOS backend has not been run on a Mac.
- UpNow breaks do not release sleep and display blocking. Pause or disable KeepAwake if you want the computer to sleep while you are away.

## Updates

On Windows the app reads [latest.json](latest.json) shortly after startup (this can be turned off) and on request from the tray. It accepts installer downloads only from this repository's GitHub Releases, rejects files over 100 MB and compares the SHA-256 with the manifest before running the installer. Manifest and installer come from the same repository and there is no separate signature, so the check catches a corrupted or mismatched download but not a compromised repository.

## Run and test from source

Python 3.11 or later:

```bash
python -m venv .venv
# Windows: .\.venv\Scripts\Activate.ps1    Linux/macOS: source .venv/bin/activate
pip install -r requirements-dev.txt
python app.py                  # add --background to start in the tray
xvfb-run -a pytest tests/ -v   # the command CI runs on Ubuntu
```

Without a display, run `pytest tests/`: the X11 tests are skipped. The Qt tests need the system `libEGL` library. The macOS tests are skipped on other systems.

## Build and release

On Windows with Python 3.11+ and Inno Setup 6:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\build.ps1
```

This produces `output\KeepAwakeSetup-vX.Y.Z.exe`. Without Inno Setup it stops after `dist\KeepAwake\KeepAwake.exe`.

To release, update `APP_VERSION` in `core.py` and `MyAppVersion` and `OutputBaseFilename` in `installer.iss`, push to `main`, then push a matching `vX.Y.Z` tag. [release.yml](.github/workflows/release.yml) builds the installer, publishes a GitHub Release and writes the new hash to `latest.json`.

## Code layout

| Path | Contents |
|---|---|
| `core.py` | Settings, schedule, version comparison and the break timer state machine, without Qt |
| `backend_windows.py`, `backend_linux.py`, `backend_macos.py` | Platform-specific calls |
| `app.py` | Tray, settings window, break dialogs, single-instance handling |
| `updater.py` | Update check, download and verification |
| `tests/` | pytest suite |

## Status and authorship

This is an inactive portfolio project. Version history is on the [releases page](https://github.com/menesdeniz1/keepawake/releases).

Mücahid Enes Deniz owns the project. He built it by directing AI coding agents: the commits from August 2026 (Linux backend, updater, tests, CI) carry the author `Claude`, and the design specs and implementation plans for the UpNow feature are in [docs/superpowers/](docs/superpowers/).

Licence: all rights reserved, see [LICENSE](LICENSE).
