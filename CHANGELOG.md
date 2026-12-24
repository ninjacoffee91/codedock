# Changelog

Public changes to CodeDock. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions
follow [Semantic Versioning](https://semver.org/).

## [2.0.1-rc3] - 2026-12-24

**First public release of CodeDock.** Earlier versions (1.x and 2.0.0) were only used privately; the highlights of
2.0.0 are listed below because this is the first time they are published. This is a release candidate of 2.0.1:
tested on Windows and on Ubuntu, with the known issues listed at the end.

### Added

- Chat menu: **Copy the ID** and **Copy the command to resume** (the `claude --resume ...` command, already in the
  right folder, ready to paste in a terminal). Chat settings show the ID and the command, each with its own button.
- Project settings: a **Chats** tab with all of the project's chats, search by title or ID and the same two buttons.
- Chat mode: code blocks and commands get a copy button (on mouse hover or with Tab).
- **CodeDock in English.** By default it follows the system language; to choose, use Preferences > General >
  Language. The tray menu, notifications, error boxes and the Windows installer follow the same language.

### Changed

- Requests from the window now go through a small server written in Rust inside the app, in front of the existing
  one. Nothing changes on screen; it is the second step of moving CodeDock to Rust.
- From 2.0.0: the window is drawn by the system's own engine (Microsoft Edge WebView2 on Windows, WebKitGTK on Linux)
  instead of a bundled Chromium (Electron). The Windows installer went from about 114 MB to about 30 MB, and the app
  uses less memory. Screens, tabs, chats, accounts, sync and preferences stay the same.
- From 2.0.0: new icon, a quay with two containers and a chat bubble.

### Security

- From 2.0.0: the Google Drive authorization is encrypted with a local key. On Windows the key is protected by DPAPI,
  tied to your user account; on Linux it is kept in a file only your user can read (permission 0600).

### Known issues

- The Windows installer is not digitally signed yet, so Windows may show "Windows protected your PC". Click
  "More info" and then "Run anyway".
- The Linux package was tested on Ubuntu running under WSL, not yet on a regular Linux desktop.
- Windows: under a very heavy burst of requests, the new internal server can briefly run out of network connections.
  This was not seen in normal use; a fix is planned for the final 2.0.1.
- After CodeDock restarts, a window still showing the old page may get a network error instead of the "reload"
  notice. Press F5.

[2.0.1-rc3]: https://github.com/ninjacoffee91/codedock/releases/tag/v2.0.1-rc3
