# Changelog

All notable changes to Blinds are documented here. The project follows [Semantic Versioning](https://semver.org/).

## [1.0.1] — 2026-12-08

### Changed
- Downloads and updates now come from the public [blinds-releases](https://github.com/zerovora-studio/blinds-releases) page, so anyone can download Blinds and installed copies can update themselves

## [1.0.0] — 2026-12-08

First release, for Windows and macOS.

### Cover
- One global shortcut lowers and raises the blinds on every display; default `Shift + ~` on both platforms, customizable with a shortcut recorder
- Hot corner: push the pointer into a chosen screen corner to lower the blinds and again to raise them, even while the pointer is hidden (corners that lead onto another display are ignored)
- Eight built-in screens: system update (title, subtitle and footer editable; default text follows the interface language), startup disk check, security scan, spreadsheet, build log, system crash (stop error screen on Windows, restart screen on macOS), empty desktop (your wallpaper with the taskbar or menu bar) and lock screen (your wallpaper with a live clock)
- Or a custom image (PNG, JPG, BMP, GIF) shown filled, fitted or stretched; Blinds keeps a private copy
- Clicks, `Alt + F4` and `⌘Q` are ignored while the blinds are down
- Optional PIN (4 to 8 digits, stored as a salted hash) to raise the blinds; five wrong tries pause input for 30 seconds; locking the computer and signing back in also raises them, so a forgotten PIN never locks you out
- Optional: hide the mouse pointer while the blinds are down
- Sound: keep, mute, or pause playing video and music (resumed when the blinds go up; Windows only presses Play/Pause when sound is actually playing); sound the user had already muted stays muted, and if Blinds is ended while it has muted the sound, it unmutes on the next start
- Lower when idle: the blinds come down by themselves after 1, 5 or 10 minutes without keyboard or mouse input
- Cover all displays or only the main one; the tray / menu bar icon changes while the blinds are down

### App
- English and Chinese interface; follows the system language, switchable live in Settings → General → Language
- Settings window with General, Shortcut, Appearance and About pages, a live cover preview and a full-screen preview; light and dark mode
- Menu with **Lower blinds** (with the shortcut shown on the right), **Cover screen** and **Hot corner** submenus, Settings, start at login and quit
- Windows: native Windows 11 style tray menu (check marks, bold default action, rounded corners, dark mode); a left or right click opens it
- Windows: a start-up notification card in the Blinds style instead of the system balloon, with the shortcut shown as keys
- macOS: menu bar menu with SF Symbols icons
- Start with Windows / Open at login (macOS 13+)
- Welcome window on first start, where you also choose English or Chinese
- Updates: when online, Blinds checks GitHub for a newer version (at start, when the network comes back, then every six hours; can be turned off). A found update shows in the menu and in a small window; **Update Now** downloads it, verifies its SHA-256, replaces the app in place and starts it again
- About: check for updates now and reset all settings to their defaults
- No account and no data collection; the only connection is the optional update check
- Windows: single `Blinds.exe`, no installer, runs on the .NET Framework 4.x built into Windows 10/11
- Windows: portable mode: with a file named `portable` next to `Blinds.exe`, settings are kept in a `Blinds Data` folder beside it
- macOS: `Blinds.dmg` with a universal app (Apple silicon + Intel, macOS 12+); needs no special permissions
- Freeware [License Agreement](LICENSE.md) and [Privacy Policy](PRIVACY.md), readable in Settings → About in a document viewer with a slim overlay scrollbar
