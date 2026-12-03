# macnocker

**Knock on your MacBook to control your Mac.**

macnocker is a menu bar app that feels taps on your MacBook's body through its built-in motion sensor and turns single, double and triple knocks into actions. Open apps, run Apple Shortcuts, control music, take screenshots, lock your screen, and more. No extra hardware needed.

macnocker is **free to download and use.**

## Download

**[Download macnocker 1.0.0](download/macnocker-1.0.0.zip)** (click the link, then click the download button on the right side of the page)

## Requirements

- macOS 13 Ventura or later
- An Apple Silicon Mac
- **For knock detection:** an M2 or later MacBook. Older or desktop Macs can still use **Trackpad Tap Mode** (hold a key and click).

## Install

1. Unzip the download and drag **macnocker.app** into your **Applications** folder.
2. Open macnocker. macOS will say it can't verify the app. Click **Done**.
3. Open **System Settings > Privacy & Security**, scroll down to the message about macnocker, and click **Open Anyway**. Confirm with your password. You only need to do this once.
4. Look for the hand icon in your menu bar. The first launch opens the **Test & Feel** tab.
5. Click **Install Sensor Helper** when the banner appears and enter your password. macOS only lets a privileged process wake the motion sensor, so a tiny helper does exactly that and nothing else.
6. Grant **Accessibility** access when asked (General tab > Grant Access). It's needed for shortcut, media key and editing actions, and for ignoring knocks while you type.
7. Knock on your MacBook and watch the meter. Pick the Knock Feel that suits you, then assign actions.

## What it can do

| | |
|---|---|
| **Knocks** | Single, double and triple knock, each with its own action |
| **Media** | Play/pause, next, previous, mute, volume |
| **System** | Screenshot (full or area), lock screen, sleep display, Mission Control, app windows, show desktop, switch desktops, Spotlight |
| **Editing** | Copy, paste, cut, undo, redo, select all, next/previous tab, close window |
| **Automation** | Any keyboard shortcut, open an app, open a website, run an Apple Shortcut, run a shell command |
| **Reactions** | Screen flash, shockwave, show text, random |
| **App rules** | Different actions while a specific app is in front (for example, Spotify) |
| **Knock Feel** | Gentle Tap, Normal Knock, Firm Knock, Slap, or a custom threshold, with a live meter to calibrate |
| **Trackpad Tap Mode** | Hold a key (Option by default) and click 1 to 3 times |

Typing, trackpad clicks and macnocker's own sounds are filtered out so they don't count as knocks.

## Privacy

macnocker runs entirely on your Mac. It doesn't collect, send or store any of your data anywhere else. The only time it goes online is if you assign the "open a website" action yourself.

## Tips and troubleshooting

- **Knocks don't register:** open Test & Feel, knock, and watch the meter. Switch to Gentle Tap or drag the custom threshold below your knocks' peaks.
- **Random triggers:** switch to Firm Knock, or turn on "Ignore knocks while typing."
- **Be careful what you assign.** A bump on the desk can register as a knock, so don't put anything destructive (deleting files, shutting down) on a single knock.
- **Helper log:** `/var/log/macnocker-sensord.log`

## Uninstall

1. Quit macnocker from its menu bar icon.
2. Drag **macnocker.app** from Applications to the Trash.
3. Remove the sensor helper and settings by pasting this into Terminal (it asks for your password):

   ```bash
   sudo launchctl bootout system/com.macnocker.sensord; sudo rm -f /Library/PrivilegedHelperTools/com.macnocker.sensord /Library/LaunchDaemons/com.macnocker.sensord.plist /var/run/macnocker.sock; defaults delete com.macnocker.app
   ```

4. Optionally remove macnocker from **System Settings > Privacy & Security > Accessibility**.

## Bugs and feature requests

Use the [Issues tab](../../issues/new/choose). Please include your MacBook model, macOS version and macnocker version.

## License

macnocker is free to use but is **not open source**. Use of the app is governed by the [End User License Agreement](EULA.md). The source code is not included in this repository. Third-party licenses are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Copyright (c) 2026 Kumail Hassan. All rights reserved.
