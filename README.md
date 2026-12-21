# XEL9 Cleaner (XEL9-C)

**Clean safely. Run light.**

XEL9 Cleaner is a PC cleanup and optimization app for Windows, macOS and Linux. It finds caches, temporary files, logs, big files, duplicate files and startup items, shows you what it found, and removes only what you choose. Nothing is deleted until you press **Clean**. No ads, no prompts to pay, no usage tracking.

## Download

Current version: **0.18.0**.

| System | Download |
|---|---|
| **Windows 10 and 11** (64-bit) | [XEL9-C installer (.exe)](https://github.com/xel9-update/xel9-cleaner/releases/download/XEL9-C-v0.18.0/XEL9-C_0.18.0_x64-setup.exe) |
| **macOS** (Apple Silicon and Intel) | [XEL9-C disk image (.dmg)](https://github.com/xel9-update/xel9-cleaner/releases/download/XEL9-C-v0.18.0/XEL9-C_0.18.0_universal.dmg) |
| **Linux** (64-bit) | [.deb](https://github.com/xel9-update/xel9-cleaner/releases/download/XEL9-C-v0.18.0/XEL9-C_0.18.0_amd64.deb) · [.rpm](https://github.com/xel9-update/xel9-cleaner/releases/download/XEL9-C-v0.18.0/XEL9-C-0.18.0-1.x86_64.rpm) · [AppImage](https://github.com/xel9-update/xel9-cleaner/releases/download/XEL9-C-v0.18.0/XEL9-C_0.18.0_amd64.AppImage) |

All files, including the command-line tool and checksums: [Releases](../../releases).

## Install

- **Windows:** run the downloaded file and follow the steps. Version 0.18.0 is not yet code-signed, so Windows SmartScreen may warn you: check that the file came from this page, then choose "More info → Run anyway".
- **macOS:** open the `.dmg` and drag XEL9-C into the **Applications** folder.
- **Linux:** double-click the `.deb` or `.rpm` to install it. The AppImage runs as it is once you make it executable.

## What it does

- **Smart Scan:** one button checks everything with recommended settings (caches, privacy traces, risky startup items, big files, duplicates, empty folders, memory). A scan never deletes anything.
- **System cleanup:** caches, temporary files, logs, browser and AI-app caches, developer-tool caches. Each item shows a risk level and a one-line explanation in plain words.
- **Space map:** see which folders take the most space.
- **Large and duplicate files:** find them and send them to the Trash. One copy of every duplicate is always kept.
- **Startup items:** see what starts when you sign in, with warning signs. You can turn items off and back on; nothing is deleted.
- **Remove programs:** removes an app together with the files it leaves behind.
- **Tools:** external drives (eject and clean junk files), software updates, memory optimize, and on Windows privacy settings, services, saved Wi-Fi and broken registry paths. All are opt-in and, where possible, reversible.
- **Recovery archive:** optionally keep a compressed, encrypted copy of cleaned logs and developer caches for a few days (needs XEL9-Z).
- **Desktop app and command line:** the `x9c` command can do everything the app does, even on a server without a screen.

## Safe by design

- Nothing is removed until you press **Clean**, and every delete is checked again right before it happens.
- Your documents and photos are never selected for you.
- Large and duplicate files go to the Trash, so you can get them back.
- Startup items are only turned off, never deleted.
- Browser passwords, cookies you want to keep and sign-in sessions are protected.
- No telemetry. The app connects to the internet only when you check for updates, and that is off by default.

## How to use it

The [wiki](../../wiki) has a user guide.

- [Installation and Updates](../../wiki/Installation-and-Updates)
- [Desktop App Guide](../../wiki/Desktop-App-Guide): scanning, cleaning, tools, settings
- [Command-Line Guide](../../wiki/Command-Line-Guide): the `x9c` command for people who work in a terminal

## Updating

Open **Settings → Updates** in the app and click **Check now**, or turn on "Check for updates when the app starts". Downloaded updates are signature-checked before they are installed.

To do it by hand, download the file for your system from the table above and install it over the existing app. Your settings stay as they are.

## Download safely

- Get XEL9-C **only from this page and https://www.xel9.com**.
- The macOS app is signed and notarized by Apple. Windows files are signed by "1Pixel Inc." from the next version on; 0.18.0 is not yet signed.
- To check that a download is intact, see [Installation and Updates](../../wiki/Installation-and-Updates).

## Contact

For questions and problem reports, use the contact details on the [website](https://www.xel9.com).

---

© 2026 XEL9 by 1Pixel Inc. All Rights Reserved.

XEL9-C is software of 1Pixel Inc. The files here are provided for installing and updating the app; modifying, redistributing or selling them without permission is not allowed. Licenses of the third-party components are listed in the app under **Settings → About**.
