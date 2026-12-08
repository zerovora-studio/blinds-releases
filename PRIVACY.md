# Blinds Privacy Policy

**Version 1.0 · Effective December 8, 2026**

This Privacy Policy explains how Blinds for Windows and macOS (the "Software"),
made by Zerovora Studio ("we", "us"), handles information. In short: **Blinds
does not collect, store on our side, share or sell any personal data.**

## 1. Information we collect

None. The Software has no accounts, no sign-in, no analytics, no crash
reporting, no advertising and no tracking of any kind. It never sends
information to Zerovora Studio. Its only connection to the internet is the
update check described in section 7.

## 2. Information stored on your device

To work, the Software keeps a small amount of information **only on your own
device**:

| What | Why | Where |
|---|---|---|
| Your settings (shortcut, hot corner, cover screen, its text, language and switches) | to remember your choices | Windows: `%APPDATA%\Blinds\config.ini`, or the `Blinds Data` folder next to `Blinds.exe` in portable mode<br>macOS: `~/Library/Preferences/com.zerovora.blinds.plist` |
| A salted hash of your PIN, if you set one (never the PIN itself) | to check the PIN before the blinds go up | stored with your settings |
| A note that Blinds has muted the sound, while it has | to unmute on the next start if Blinds was ended while the blinds were down | Windows: `muted.flag` in the settings folder<br>macOS: with your settings |
| A copy of the cover image you choose, if any | so the cover keeps working if you move or delete the original | Windows: `%APPDATA%\Blinds\`<br>macOS: `~/Library/Application Support/Blinds/` |
| When the last update check ran, and the newest version Blinds has told you about | to check only every few hours and announce each version once | Windows: `update-check.txt` and `update-announced.txt` in the settings folder<br>macOS: with your settings |
| A start-at-login entry, if you turn it on | to start Blinds when you sign in | Windows: the `Run` key of your user registry<br>macOS: Login Items |

This information never leaves your device and we cannot access it. You can
delete it at any time by turning off start at login, quitting Blinds and
deleting the files listed above.

## 3. Screen content, keystrokes, pointer and audio

Blinds listens only for the one shortcut you choose, through the operating
system's global shortcut feature. If you turn on a hot corner, it checks whether
the pointer is in that corner. If you turn on "Lower when idle", it asks the
operating system how long ago the last keyboard or mouse input happened; it
never sees which keys were pressed. If you choose to pause media, it checks only
whether sound is currently playing; it never records or listens to that sound.
The "Empty desktop" and "Lock screen" covers show your current desktop picture,
which Blinds reads from your own computer when it draws them; it is not copied or
sent anywhere. If you turn on "Lock screen" on macOS, your name as shown on your
Mac appears on it, the same as on the real lock screen. Blinds does not record
keystrokes, capture the screen, or read the content of other apps.

## 4. Permissions

Blinds does not ask for special permissions. On macOS it does not need
Accessibility, Screen Recording, Camera, Microphone or Full Disk Access. If you
choose to mute or pause sound, it uses the system's standard volume setting and
media controls, the same ones as the keyboard's mute and play/pause keys.

## 5. Sharing and selling

We do not share, sell or rent personal data, because we do not have any.

## 6. Children

The Software does not collect personal data from anyone, including children.

## 7. Update check

While your device is online, the Software asks GitHub (api.github.com) about
once every six hours whether a newer version of Blinds has been released. The
request contains only what any web request contains, such as your IP address,
and the Software's name and version; nothing about you or your use of Blinds is
sent. If you choose **Update Now**, the new version is downloaded from GitHub,
checked against the fingerprint GitHub publishes for it, and installed in place
of the current one. GitHub handles these requests under its own privacy policy.
You can turn the automatic check off under Settings → About → **Check for
updates automatically**; Blinds then connects only when you click **Check for
updates**.

## 8. Downloads

If you download Blinds from a website such as GitHub, that website may collect
information under its own privacy policy. This policy covers only the Software.

## 9. Changes to this policy

If a future version of the Software changes how it handles information, we will
update this policy and change its version and effective date before that version
is released.

## 10. Contact

Questions about this policy: Zerovora Studio

- Email: zerovora.studio@gmail.com
- Web: https://github.com/zerovora-studio

© 2026 Zerovora Studio. All rights reserved.
