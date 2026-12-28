# Tures55 Resolve-REAPER Bridge

[🇮🇹 Italiano](README.md) · 🇬🇧 English

**Send a DaVinci Resolve timeline to REAPER, edit it there, and bring it back to Resolve from a menu.**
Free, for Windows; donors receive the complete source code, for personal use. It works with the **free** DaVinci Resolve too, and Python is not needed.

### ⬇️ [Download the latest version](https://github.com/Tures55/tures55-resolve-reaper-windows/releases/latest)

You only need the **Setup** file (about 2 MB). No administrator rights needed.

### 🎬 Video guide (3 minutes)

[![Watch the video guide](presentazione/video-en.jpg)](https://youtu.be/39VL6oGNjAc)

From the download to the return trip to Resolve, with the limits to know. The menus in the video are in Italian, with the English names shown on screen. [Italian version](https://youtu.be/tJhX6Cu-dzA)

![The full round trip](presentazione/giro.gif)

## How to use it

| | Where | Menu item | What happens |
|---|---|---|---|
| 1 | **Resolve** | Workspace > Scripts > **Send to REAPER** | the open timeline opens in REAPER, in a new tab (if REAPER is closed, it starts by itself) |
| 2 | **REAPER** | – | edit: move, cut, trim, fade, set volumes, add your audio plugins. Save if you want to keep the project |
| 3 | **REAPER** | Extensions > **Send to DaVinci Resolve** | prepares the scenes and the full audio, with your effects |
| 4 | **Resolve** | Workspace > Scripts > **Get from REAPER** | a **new timeline** is created and checked; the original one is not touched |

Each step ends with a message saying what arrived, what changed and what does not add up. Choose English in the installer to get English menus and messages.

![The edit in REAPER](presentazione/2-in-reaper.png)

**Scene thumbnails:** scenes up to 60 seconds and photos show a picture right on the item, together with handles and fades. Longer clips, or a single video, have a muted "Miniature" track above them with a strip of frames. The video guide and the animation still show the previous version, with the strip for every scene.

## What is carried over and what is not

**From Resolve to REAPER:** video, photo and audio clips in place, cuts, constant speeds, dissolves and fades, clip volumes, markers, track names, frame rate and video size.

**Not visible in REAPER** (but kept in Resolve): Fusion effects, colour grading, zoom and crop, equalizer and audio plugins, track volumes.

**On the way back:**
- if the scenes did **not** change, the original timeline is duplicated with all its effects and only the audio changes;
- if the scenes **did** change, they are rebuilt one by one, and the bridge puts back Fusion effects, colour, zoom and crop from the original timeline. If a scene got longer or shorter, check its effect again;
- the audio comes back as **one track**, already mixed in REAPER, not as separate clips.

**Other limits:**
- titles, generators, compound clips, frozen or reversed clips are empty placeholders in REAPER, and subtitles are not shown: the message tells you;
- special transitions become plain dissolves;
- variable speeds (ramps) have not been tested;
- REAPER must be able to read your videos;
- "Get from REAPER" saves the Resolve project after creating the new timeline.

## What you need

- **Windows 10 or 11**, 64-bit
- **DaVinci Resolve 20** or newer. Tested with **20.3 free**; the Studio version and older versions have not been tested
- **REAPER 7**, 64-bit. Tested with **7.11** and **7.86**
- **ffmpeg.exe**, optional: only for the **scene thumbnails** in REAPER. Put it in REAPER's `UserPlugins` folder (in REAPER: Options > Show REAPER resource path) or in the PATH. Everything else works without it

Python, SWS and ReaPack are not needed.

## Installing

1. Close REAPER (the installer asks: REAPER rewrites its menus when it closes).
2. Open the Setup. It finds REAPER by itself; for a portable copy, choose its `reaper.exe`.
3. If Resolve was open and the items do not appear, close and reopen it.

> Windows SmartScreen may warn that the program is unsigned: "More info" → "Run anyway".

**What it changes in REAPER:** it adds one item to the Extensions menu without changing the others, and first backs up the menu files in the `Copie del Ponte Resolve-REAPER` folder. It also adds a tiny extension (3 KB) that makes the Extensions menu appear in a REAPER with no other extensions. If you had never customised that menu, the items of SWS and others move to the "Default menu: Main extensions" submenu.

**To update**, open the new Setup over the old one. **To remove it**, use Windows Settings > Apps: it removes the menu items and the program, never your work.

Portable REAPER copies are supported but not thoroughly tested yet.

## Anonymous computer count

Once a day the program downloads a tiny file from GitHub, only to count how many computers use it. It sends no names, identifiers or content. As with any download, GitHub sees the Internet address; we only see the total.

It only happens when you use one of the bridge's menu items, never by itself in the background. It is on by default. **To turn it off** (or on again) open the Setup again and untick "Anonymous computer count": your choice is kept in updates. Without Internet the count is skipped and the bridge works just the same.

## Where your work goes

In a new folder for each send, named after the timeline, date and time, inside the project folder set in REAPER or, if none is set, in `Documents\REAPER Media`. Your videos are neither copied nor modified. Do not move the folder before bringing the work back.

---

☕ If you find it useful: https://buymeacoffee.com/tures1955 · Problems: [Issues](https://github.com/Tures55/tures55-resolve-reaper-windows/issues)

### License
Free for personal use. You may share the original installer, free of charge and unmodified, linking to this official page: https://github.com/Tures55/tures55-resolve-reaper-windows

The source code is not public: those who support the project with a [donation](https://buymeacoffee.com/tures1955) receive it in full, for personal use.

Independent project, not affiliated with Blackmagic Design or Cockos. DaVinci Resolve and REAPER are trademarks of their respective owners.
