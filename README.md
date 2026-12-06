# Claude Session Keeper

<img src="banner.png" alt="Claude Session Keeper" width="164" align="right">

Claude Session Keeper autosaves every running [Claude Code](https://docs.claude.com/en/docs/claude-code) session on Windows and, after a restart, reopens each one in its own folder, shell and terminal, with the same flags and tab name. A terminal closed by accident, a restart for Windows Update or a dozen Claude tabs no longer cost the thread of your work.

## Download

Get **`ccsk-setup-<version>.exe`** from the [latest release](https://github.com/nguyenhx2/ccsk-releases/releases/latest) and run it.

- Installs for the current user (`%LOCALAPPDATA%\Programs\ccsk`); no administrator rights.
- Windows 10 or 11, 64-bit.
- The installer is not code-signed yet, so Windows SmartScreen may warn on first run: choose **More info → Run anyway**.
- Each release lists the SHA-256 of its installer. The app checks it before installing an update.

## Features

- Saves the running sessions on a timer, and once more when Windows shuts down, signs out or restarts.
- After you sign in, reopens every interrupted session as a tab in the terminal it ran in.
- Lists every session Claude Code has run (status, folder, branch, first prompt, last activity); resume, rename or delete any of them.
- Keeps each run as a snapshot that can be restored, named and pinned.
- Checks for updates in the background (every 10 minutes by default), shows what is new, and installs a new version in one click.
- English, Tiếng Việt, 日本語, 한국어, 简体中文, 繁體中文, Русский, Deutsch, Français, Español.

## Updates

The app reads the latest release of this repository. Set the interval or turn the check off in Settings → Updates.

## License

MIT, see [LICENSE](LICENSE). This repository holds releases only.

Claude and Claude Code are trademarks of Anthropic. Claude Session Keeper is an independent tool, not made or endorsed by Anthropic.
