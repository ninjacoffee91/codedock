# Changelog

Public changes to CodeDock. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions
follow [Semantic Versioning](https://semver.org/).

## [Android 0.5.0] - 2027-01-02

Public preview of the Android app. The new features need CodeDock 2.8.0 on your computer.

### Added

- Dictation: the phone records and Whisper on your Windows computer transcribes.
- Search in the chats of every project on the connected computer.
- What each answer changed, with comments on a line.
- Bring a project from Google Drive to the computer, with a summary and fingerprint or screen lock.
- New permission: microphone, used only while dictating.

## [2.8.0] - 2027-01-02

### Added

- Optional voice dictation on Windows, with Whisper running on your computer.
- Search in all chats, including other accounts and archived ones (Ctrl+Shift+F).
- What each answer changed: files, lines and comments on a line.

### Changed

- Bringing a project from Google Drive through remote access now requires a summary of the changes. Computers on 2.7.0 or older can no longer do it on a 2.8.0 computer.
- If the project's Claude account is signed out, chats open with the first signed-in account and say so.

### Fixed

- Access to another computer could drop and reconnect endlessly.

## [Android 0.4.0] - 2026-12-31

🎆 *Released on New Year's Eve. Happy New Year, and thanks for reading! / Feliz Ano Novo!*

Public preview of the Android app. Files and Artifacts need CodeDock 2.7.0 or newer on your computer.

### Added

- Download files from the computer (from a path in a chat or the new Files tab), with resume and checksum, to Downloads/CodeDock.
- Install an APK right after downloading it, showing package, version and checksum first.
- Send files to the computer's Downloads/CodeDock.
- A chat's Artifacts, in the menu.
- Fingerprint or screen lock before downloading, valid for 5 minutes.
- New permission: install unknown apps, used only by the Install button.

### Fixed

- In the open chats list, a chat at the usage limit was narrower than the others.

## [2.7.0] - 2026-12-31

🎆 *Released on New Year's Eve. Happy New Year, and thanks for reading! / Feliz Ano Novo!*

### Added

- Files from paired computers: browse project folders, download, and send to `Downloads/CodeDock`, with resume and checksum.
- "Download to this computer" on paths mentioned in chats and in Artifacts; Artifacts panel in chats on another computer.
- Per-project reach ("Files from afar") and a global switch in "Access to this computer".
- Unsent text and attachments restored after restarting CodeDock (local only, 30 days).
- Optional phone notices through ntfy, with generic text (off by default).

### Changed

- Already paired devices can download project files and files mentioned in chats, and send files, unless turned off.
- Answers appear gradually and already formatted; scrolling up is no longer undone.

### Fixed

- Build-machine folder paths no longer embedded in the programs.

## [Android 0.3.0] - 2026-12-30

Public preview of the Android app. Agent switching, held messages and stopped tabs need CodeDock 2.6.0 or newer on your computer.

### Added

- Switch between Claude and Antigravity in the same chat, from the agent icon in the message box.
- Deliver and Discard for messages held by Claude Code (fingerprint or screen lock when the receiving chat is permissive).
- Chats reopened stopped by CodeDock 2.6.0 show as stopped; Continue starts the agent.
- Copy text from the terminal, in a sheet where long-press selection works.

### Fixed

- "Connected again" no longer covers another notice.
- The Run button in path confirmations only activates after scrolling long arguments to the end.

## [2.6.0] - 2026-12-30

### Added

- Icon-based message box (one line at rest, full width when typing) with attach, mode, agent, model and Enter icons.
- Deliver and Discard controls for messages held by Claude Code (locally and from paired devices).
- Reopen previously open tabs on startup (stopped by default; optional auto-start preference, off by default).
- Warning when turning on permissive mode while chats are open.
- Double-clicking a project opens its Chats tab.

### Changed

- Artifacts button moved to the top-right corner of the chat and into the chat menu.
- "Hand over to ..." removed from the bar; switch agents directly from the message box icon.
- A project's permissive mode now carries over when switching agents (with notice on the first switch).

### Security

- Fixed Antigravity chats started in permissive mode continuing to act without asking after switching to "Ask permission"; the process now reopens in the same chat with the selected mode.

### Fixed

- Losing permissive mode when switching agents or showing a different mode than the running process after reopening a shared chat.
- Antigravity permissive option disappearing or failing to toggle back after switching agents.

## [2.5.0] - 2026-12-30

Windows and Linux.

### Added

- Claude and Antigravity in the same chat: switch agents in the same tab, and the other one knows what has been said. "Split the agents" gives back the two chats.
- Artifacts panel: files, deliverables, paths, links and code blocks from the chat, with filters and search.
- A notice when Claude Code holds a message from another chat because only one of the two is in permissive mode.

### Known issues

- The Android preview (0.2.0) has not been confirmed with this version yet.
- Linux: the automated tests did not run on Linux for this version, and its package has not been installed on a Linux desktop yet; Google Drive sync on Linux has not been tested with the real Google service.

## [Android 0.2.0] - 2026-12-29

Public preview of the Android app, for CodeDock 2.3.0 or newer on your computer.

### Added

- Terminal, with a bar for Esc, Tab, Ctrl, arrows and Paste.
- Sign in to Claude and Antigravity accounts, when allowed on the computer.
- Paths in a chat become links; running a file asks for confirmation and fingerprint or screen lock.

### Changed

- Reconnecting downloads only the terminal on screen.

### Known issues

- No copying from the terminal, no file download and no notifications while the app is closed.
- Tested on one phone and on an Android 16 emulator; Android 8 to 15 not tested.

## [2.4.0] - 2026-12-29

Windows and Linux.

### Changed

- CodeDock is now a single program, written in Rust: Node.js is no longer in the package. The Windows installer went from 30.6 MB to 4.1 MB, and the Linux package from 57.0 MB to 5.7 MB. Features, files, accounts and paired devices stay the same.
- A copy of the preferences is kept before the first change (`settings.antes-da-2.4.0.json`). To go back, install 2.3.1 over it.

### Fixed

- A file that is not in UTF-8 lost its accented characters when saved in CodeDock. It now opens as read-only, with the reason.

### Known issues

- The Android preview (0.1.3) has not been confirmed with this version yet.
- Linux: this version's package has not been installed on a Linux desktop yet; Google Drive sync on Linux has not been tested with the real Google service.

## [2.3.1] - 2026-12-27

Windows and Linux.

### Fixed

- A chat from another account lost its name when it went from Chat mode to the Terminal. The copy now shows the original chat's name.

### Known issues

- Linux: this version's package has not been installed on a Linux desktop yet; Google Drive sync on Linux has not been tested with the real Google service.

## [2.3.0] - 2026-12-27

Windows and Linux.

### Added

- Paths mentioned in a chat become links: open, show in folder, copy or run, always showing the real path.
- Running a program asks first; for shortcuts, it shows the target and the arguments.
- Option to allow paired devices to sign in to the accounts, off by default.

### Security

- More files that usually hold secrets are refused to paired devices in the file window.

### Fixed

- Folder names reserved by Windows are refused, with the reason.
- "Resume the last chat" could fail to open the tab.
- Send button cut off in a very narrow chat.
- On exit, programs opened by the chats are ended too.
- Folders with `%` in the name could open the wrong one in VS Code and in the external PowerShell window.

### Known issues

- Linux: this version's package has not been installed on a Linux desktop yet; Google Drive sync on Linux has not been tested with the real Google service.

## [Android 0.1.3] - 2026-12-27

First public preview of the Android app, a remote control for CodeDock 2.2.2 or newer on your computer.

### Added

- Projects and chats of the paired computer, new chats, permission requests, attachments and photos.
- Open a new project and switch a project's Claude account, confirmed with fingerprint or screen lock.

### Known issues

- No terminal, no file download and no notifications while the app is closed.
- Tested on one phone and on an Android 16 emulator; Android 8 to 15 not tested.

## [2.2.3] - 2026-12-27

Windows and Linux.

### Added

- Log in to Claude and Antigravity accounts without a terminal tab.
- Preference: Enter sends or adds a line. Ctrl+Enter always sends.

### Changed

- The send button is an icon; in a narrow chat, the other buttons too.
- Choosing a chat always shows the end of it.

### Security

- Paired devices can no longer read or write files that usually hold secrets through the file window.

### Fixed

- A removed device could block its own new pairing for a few minutes.
- A lost message could disappear when another window had sent the same sentence.
- Closing a tab could, rarely, end an unrelated program whose process number had been reused (Windows).
- A terminal tab closed right after opening could leave the program running.
- Large border on the "permissive" badge.

### Known issues

- Linux: tested on a test install of Ubuntu 26.04; Google Drive sync on Linux has not been tested with the real Google service.

## [2.2.2] - 2026-12-26

Windows only for now.

### Fixed

- In a chat on another computer that had gone offline, a message disappeared from the box without being sent. The text and the
  attachments now stay, with a notice.
- A message that is not confirmed within 8 seconds returns to the box. After reconnecting, it is removed if it had arrived.
  Nothing is sent again on its own.
- Without a connection, permission answers and mode or model changes looked done when they were not.
- The text in the box is recovered after CodeDock restarts, when the chat is reopened in the same window.

## [2.2.1] - 2026-12-26

Windows only for now.

### Fixed

- With a paired computer turned off, the project list stayed empty for about 20 seconds at startup. It no longer waits for
  other computers, and shows "Reading the projects…" while it loads.
- Clicking a chat several times in a row could open it in more than one tab.
- A late reply could bring back a tab that had already been closed.

## [2.2.0] - 2026-12-26

Windows only for now. **If you sync with Google Drive, you need this version:** the Google credential built into earlier
versions was replaced on December 26, 2026, and the old one was deleted. Your connection, files and chats are kept.

### Added

- "Chats": the project name is now a list, to switch projects without going back to "Projects". It shows every project that
  is not hidden, with your categories and a ★ on favorites. Open tabs do not change.

### Changed

- The built-in Google credential is new. If you entered your own credential, nothing changes.
- Tabs have two lines, at the same height as before: the chat title on top; the project, the account (with more than one)
  and the state below. The strip on the left is the project's color.
- Permissive mode shows on the tab as a red open padlock, which does not disappear when the tab gets narrow.
- In the chat list, the title takes the whole line. In the Compact list each chat now takes two tight lines.

### Fixed

- After `/rename`, the tab kept the old title.
- With CodeDock in English, "continues", "agent", "from <computer>" and the titles of the sign-in, install and update tabs
  showed in Portuguese.
- When Google refuses the credential, CodeDock now says what to do, instead of repeating Google's technical message.
  Automatic sync also reports it; before, it failed silently.

### Known issues

- Linux: there is no 2.2.0 package yet. With the 2.1.0 package, Google Drive sync should stop working until a new package is
  out. Everything else keeps working.
- The Windows installer is not digitally signed yet.
- In a very narrow tab with a state badge and two accounts, the account name may shrink to one letter.
- The two editor issues listed in 2.1.0 remain.

## [2.1.0] - 2026-12-25

First stable release. It includes everything in 2.0.1-rc3, the fixes of the final 2.0.1 (never published on its own)
and the third step of moving CodeDock to Rust.

### Added

- "Claude Code and accounts": each account's card shows, below the limit line, the tabs stopped at that account's
  usage limit, with the "Continue with Antigravity…" (or "with Claude") button. It never switches accounts.
- Files with many lines open read-only, so the window does not freeze, with an **Edit anyway** button: always above
  10,000 lines and, below that, when the window's engine is slow to make the file editable (CodeDock measures it).

### Changed

- The folder picker of "New project", the project's file tree, file search, opening and saving files in the editor
  and "Agent instructions" (CLAUDE.md and AGENTS.md) are now handled by the app itself, in Rust. Nothing changes on
  screen. Saving still checks whether the file changed outside CodeDock and keeps the BOM and Windows line breaks.
- The editor saves files up to 2 MB, the same limit as opening (before, only up to about 60 KB). Above that it shows a
  clear error instead of "The CodeDock service did not respond".
- The message about a busy port is clearer.

### Fixed

- Windows: under a very heavy burst of requests, the internal server no longer runs out of network connections
  (known issue of 2.0.1-rc3).
- After CodeDock restarts, a window still showing the old page gets the "reload" notice again instead of a network
  error (known issue of 2.0.1-rc3).
- If the internal service stops, the window gets an error right away instead of waiting.
- Clicking Save twice in a row no longer fails: one save waits for the other. Temporary files left by a crash in the
  middle of a save are cleaned up by the next save in that folder.
- In the Terminal, the last line is no longer cut off at the bottom of the window.
- Startup error details follow the app's language.

### Security

- Saving never writes outside the project folder, not even when another program swaps a folder in the path for a
  link in the middle of the save.

### Known issues

- The Windows installer is not digitally signed yet, so Windows may show "Windows protected your PC". Click
  "More info" and then "Run anyway".
- The Linux package was tested on Ubuntu running under WSL, not yet on a regular Linux desktop.
- On some window engines, after "Edit anyway" on a huge file, opening another file may take a few seconds. Close the
  big tab.
- Typing in the very first instant after a file opens may be lost.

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
  instead of a bundled Chromium (Electron). The Windows installer went from about 119 MB to about 30 MB.
  Screens, tabs, chats, accounts, sync and preferences stay the same.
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

[Android 0.5.0]: https://github.com/ninjacoffee91/codedock/releases/tag/android-v0.5.0
[2.8.0]: https://github.com/ninjacoffee91/codedock/releases/tag/v2.8.0
[Android 0.4.0]: https://github.com/ninjacoffee91/codedock/releases/tag/android-v0.4.0
[2.7.0]: https://github.com/ninjacoffee91/codedock/releases/tag/v2.7.0
[Android 0.3.0]: https://github.com/ninjacoffee91/codedock/releases/tag/android-v0.3.0
[2.6.0]: https://github.com/ninjacoffee91/codedock/releases/tag/v2.6.0
[2.5.0]: https://github.com/ninjacoffee91/codedock/releases/tag/v2.5.0
[Android 0.2.0]: https://github.com/ninjacoffee91/codedock/releases/tag/android-v0.2.0
[2.4.0]: https://github.com/ninjacoffee91/codedock/releases/tag/v2.4.0
[2.3.1]: https://github.com/ninjacoffee91/codedock/releases/tag/v2.3.1
[2.3.0]: https://github.com/ninjacoffee91/codedock/releases/tag/v2.3.0
[Android 0.1.3]: https://github.com/ninjacoffee91/codedock/releases/tag/android-v0.1.3
[2.2.3]: https://github.com/ninjacoffee91/codedock/releases/tag/v2.2.3
[2.2.2]: https://github.com/ninjacoffee91/codedock/releases/tag/v2.2.2
[2.2.1]: https://github.com/ninjacoffee91/codedock/releases/tag/v2.2.1
[2.2.0]: https://github.com/ninjacoffee91/codedock/releases/tag/v2.2.0
[2.1.0]: https://github.com/ninjacoffee91/codedock/releases/tag/v2.1.0
[2.0.1-rc3]: https://github.com/ninjacoffee91/codedock/releases/tag/v2.0.1-rc3
