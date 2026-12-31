<p align="center"><img src="Vynora.png" alt="Vynora" width="112"></p>

# Vynora

A free live wallpaper for Spotify on Mac. Turn your desktop into a full-screen album cover with gentle motion, cinematic transitions and optional synchronized lyrics.

**[Download Vynora for Apple Silicon](https://github.com/Gwenmael12/Vynora/releases/download/v1.3.0/Vynora-1.3.0-Apple-Silicon.dmg)** · [Release notes and checksum](https://github.com/Gwenmael12/Vynora/releases/tag/v1.3.0)

**Public preview** · Requires an Apple Silicon Mac, macOS 15 or newer and Spotify for Mac. Tested on macOS 27. This build is ad hoc signed and has not been notarized by Apple. macOS may block it. If that happens, wait for a notarized build.

## Get started

1. Download the disk image, open it and drag **Vynora** into **Applications**.
2. Eject the disk image and launch Vynora from Applications.
3. Play a song in Spotify and allow Spotify Automation when prompted.
4. Open the music note in the menu bar to adjust artwork, lyrics and power settings.

To start automatically, add Vynora under **System Settings → General → Login Items**. To put a shortcut on the desktop, make an alias in Finder.

## Updating Vynora

**Coming from 1.2.1?** Quit Vynora first. Open the new disk image, drag Vynora into Applications, choose Replace, eject the disk image and reopen the app.

In 1.3.0, open the music note menu → **Software Updates**. Choose **Check for Updates…** or turn on **Check Automatically** for checks roughly every six hours while running. **Install Automatically** is optional. Checks contact GitHub. Sparkle verifies the signed feed and update package. Automatic installation and relaunch on a second Mac remain unverified.

## What’s included

- Full-screen artwork, 4K wallpaper export and track transitions
- Custom images, silent video wallpapers and album-specific looks
- Local favorites, optional history and collage export
- Timed lyric files and optional online lyrics
- Battery controls and intelligent idle mode

This preview does not bundle optional AI models. Image quality depends on the original cover. Local translation needs macOS 26 or later and installed languages.

## Privacy and removal

Vynora reads Spotify playback metadata and requests cover images over HTTPS. If you enable online lyrics, it sends the title, artist, album and duration to LRCLIB. The gallery stays on your Mac. No Vynora account, subscriptions, analytics or audio capture.

The black desktop is optional. Turning Vynora off or quitting normally restores your previous wallpaper. Keep the original file available. To uninstall, quit Vynora and move it to Trash. To clear saved data first, use **Settings → Privacy & About**.

This repository hosts downloads and documentation only. The application source is private. Vynora is independent of Spotify and Apple.
