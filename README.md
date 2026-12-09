<p align="center">
  <img src="docs/images/icon.png" width="96" height="96" alt="Blinds icon">
</p>

<h1 align="center">Blinds</h1>

<p align="center"><sub>by <a href="https://github.com/zerovora-studio">Zerovora Studio</a></sub></p>

<p align="center">
  Cover every screen with a realistic decoy in one keystroke, and get your work back with the next.<br>
  Nothing underneath is closed or paused. No account, no installer. For Windows and macOS.
</p>

<p align="center">
  <a href="https://github.com/zerovora-studio/blinds-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/zerovora-studio/blinds-releases?color=2563eb"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/platform-Windows%2010%2F11%20%7C%20macOS%2012%2B-0f766e">
  <a href="LICENSE.md"><img alt="License: Freeware" src="https://img.shields.io/badge/license-freeware-1e3a8a"></a>
</p>

<p align="center">
  <a href="https://github.com/zerovora-studio/blinds-releases/releases/latest/download/Blinds.exe">Download for Windows</a> ·
  <a href="https://github.com/zerovora-studio/blinds-releases/releases/latest/download/Blinds.dmg">Download for macOS</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="README.zh-CN.md">中文说明</a>
</p>

<p align="center">
  <img src="docs/images/hero.png" width="800" alt="Blinds lowering over a show that is playing, with the lock screen on the slats">
</p>

## Features

- **Three triggers**: a shortcut (`Ctrl + ~` by default; `⌃ ~` on a Mac), a hot corner, or a few minutes away from the keyboard.
- **Eight decoy screens**: system update, disk check, security scan, spreadsheet, build log, system crash, empty desktop and lock screen (both using your wallpaper). Or any image.
- **Hard to dismiss**: clicks and `Alt + F4` / `⌘Q` are ignored. An optional PIN keeps others from raising the blinds.
- **Sound control**: keep, mute, or pause playing media. Everything resumes when the blinds go up.
- **Flexible**: all displays or only the main one, hidden pointer, portable mode on Windows.
- **Private**: no account, no telemetry; the only connection is an optional update check.
- English and Chinese, light and dark mode.

## Install

**Windows 10 / 11**: download [Blinds.exe](https://github.com/zerovora-studio/blinds-releases/releases/latest/download/Blinds.exe) and run it. If SmartScreen appears,
click **More info → Run anyway** (the app isn't code-signed yet). Nothing else to install.

**macOS 12+** (Apple silicon and Intel): open [Blinds.dmg](https://github.com/zerovora-studio/blinds-releases/releases/latest/download/Blinds.dmg) and drag Blinds to
Applications. On first launch, allow it in **System Settings → Privacy & Security → Open Anyway**.
No special permissions are needed.

A welcome window helps you choose a language and get started. Blinds updates itself: when a new
version is out, **Update Now** installs it and restarts the app, and your settings are kept.

## Usage

Press your shortcut or push the pointer into your hot corner to lower the blinds, and do it again
to raise them. Click the tray / menu bar icon to switch the cover screen, choose a hot corner, or
open **Settings**:

| Page | Options |
|---|---|
| General | pointer · sound · displays · PIN · language · start at login |
| Shortcut | shortcut · hot corner · lower when idle |
| Appearance | cover screen or image · update screen text · preview |
| About | updates · Privacy Policy · License Agreement · reset |

## FAQ

**Forgot your PIN?** Lock the computer and sign back in (`Win + L` / `⌃⌘Q`). The blinds go up.

**Another app needs `Ctrl + ~`?** Blinds owns its shortcut while it runs, so VS Code's terminal toggle (`Ctrl + `` ` ``) won't reach it. Record a different shortcut in Settings.

**Portable mode?** Put an empty file named `portable` next to `Blinds.exe`. Settings are then kept
in a `Blinds Data` folder beside it.

**Does it check for updates on its own?** Yes, when you are online: it asks GitHub whether a newer version exists, and nothing about you is sent. When one is found, **Update Now** installs it in a few seconds and Blinds starts again by itself. Turn it off under Settings → About → Check for updates automatically.

## Privacy

Blinds collects nothing. Settings stay on your computer in `%APPDATA%\Blinds` (Windows) or
`~/Library/Preferences/com.zerovora.blinds.plist` and `~/Library/Application Support/Blinds`
(macOS); delete them to uninstall completely.
See the [Privacy Policy](PRIVACY.md).

## License

Freeware for personal and work use on any number of your own computers. Not open source;
redistribution, modification and resale are not allowed. See the [License Agreement](LICENSE.md).

© 2026 [Zerovora Studio](https://github.com/zerovora-studio). All rights reserved.
