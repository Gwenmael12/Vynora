<p align="center"><img src="Vynora.png" alt="Vynora" width="112"></p>

# Vynora 2.0.1

Play a song and watch your desktop change with it. Vynora turns album covers into animated wallpapers, with timed lyrics and a different layout for each display. Free for Mac and Windows.

After you update, open Vynora to see **What’s New**. The window appears once per version. Choose **Open Settings** to try a feature or **Got it** to go straight to your wallpaper. You can reopen the notes anytime in **Settings → Privacy & About → What’s New**. New users see the welcome setup first.

## Pick your download

| Device | Installer |
| --- | --- |
| Apple Silicon or Intel Mac running macOS 15 or later | [Mac disk image](https://github.com/Gwenmael12/Vynora/releases/download/v2.0.1/Vynora-2.0.1-Universal.dmg) |
| Windows PC with Intel or AMD processor | [Windows x64](https://github.com/Gwenmael12/Vynora/releases/download/v2.0.1/Vynora-Setup-win-x64.exe) |
| Windows on ARM | [Windows ARM64](https://github.com/Gwenmael12/Vynora/releases/download/v2.0.1/Vynora-Setup-win-arm64.exe) |

**Compatibility and signing** · The Mac app is ad hoc signed and has not been notarized by Apple. The Windows installers have no verified publisher signature. If your device blocks installation, wait for a publisher-signed build. Testing covered Apple Silicon and Intel under Rosetta. Physical Intel Macs and Windows PCs still need validation. Apple Music playback was tested with a local track.

[Release notes and checksums](https://github.com/Gwenmael12/Vynora/releases/tag/v2.0.1) · [Previous release](https://github.com/Gwenmael12/Vynora/releases/tag/v2.0.0)

## Your first song

**Mac** · Quit an older copy from the music note menu. Drag Vynora into Applications, eject the disk image and open Vynora. Allow Automation for your chosen music player. Use the music note menu to reopen settings or check for updates.

**Windows** · Open the installer for your processor and confirm installation for your account. Open Vynora from Start or the tray. Check for updates in Privacy & About.

**Both** · Play a track in the Spotify or Apple Music desktop app. Choose Automatic in General if you switch between them. To keep one player in control, select it by name. Give a second display a clean artwork-only view or turn Vynora off for that display.

## Troubleshooting

- **No cover** — Open Privacy & About → Check now. Confirm that wallpaper is enabled and at least one display is active. On Mac, check Privacy & Security → Automation. On Windows, check that the player supplies artwork to Windows media controls. If Explorer hides the desktop layer, try full-screen preview.
- **Missing lyrics** — Allow online lyrics or choose a timed LRC file. Check that the display shows the full layout, lyrics are visible and Cinema mode is off. Some songs have no synced match. Online lyrics sends the title, artist, album and duration to LRCLIB.
- **A video stops on battery** — Local loops can pause to save power. Reconnect power and check motion settings. Vynora uses local video files you choose.
- **Desktop items stay hidden** — Reopen Vynora, restore desktop visibility in General and quit normally. Keep the original wallpaper file available. On Windows you can also right-click the desktop and use View → Show desktop icons.
- **Still stuck** — Save the report from Check now. Review it before sharing. Add what you expected, what happened and whether the issue repeats. Nothing is sent automatically.

## Remove Vynora

On Mac, disable launch at login, quit from the music note menu and move Vynora to Trash. On Windows, use Settings → Apps → Installed apps → Vynora → Uninstall. Local preferences and saved covers can remain after removal.

## Privacy and updates

Vynora reads player metadata. Spotify artwork loads over HTTPS. Online lyrics sends track title, artist, album and duration to LRCLIB. The gallery stays on your device. Optional update checks contact GitHub. There is no Vynora account, audio capture or analytics.

This repository hosts downloads and documentation only. Vynora is independent of Spotify and Apple.
