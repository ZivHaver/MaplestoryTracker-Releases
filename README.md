# MaplestoryTracker

A small overlay for **MapleStory Classic** that shows your **EXP per hour** while you play:
time played, EXP/hour, EXP/hour over the last 10 minutes, EXP gained and EXP at the start.

It only looks at the EXP bar on your screen. It does not touch the game, read its memory, or use the internet.

## Download
**[Download the latest version](../../releases/latest)**, then under **Assets** click:
- **`MapleStoryTrackerV…-Windows.zip`** for Windows 10 / 11, or
- **`MapleStoryTrackerV…-Linux.zip`** for Linux (work in progress, see below).

Each version's page lists what changed. The app shows the same list under Settings → View release notes.

## Install on Windows (about 1 minute)
1. Download the zip (see above).
2. Right-click the downloaded zip → **Extract All…** → **Browse…**, pick **Documents** (or any normal place, not
   Program Files) and click **Extract**. This creates a folder **Documents\MaplestoryTracker** with everything the
   app needs.
3. Open the **MaplestoryTracker** folder and double-click **MaplestoryTracker.exe**.
   Always start the app from this folder (you can make a desktop shortcut to it: right-click the exe →
   **Show more options** → **Send to** → **Desktop (create shortcut)**).
4. If Windows says **"Windows protected your PC"**: click **More info**, then **Run anyway**.
   (It says this because the app is new and not signed with a paid certificate.)
5. Windows asks **"Do you want to allow this app to make changes to your device?"**: click **Yes**.
   The app needs this because MapleStory runs as administrator; without it the keyboard shortcuts can't work in game.
6. Start MapleStory **in windowed mode**. The overlay appears on the game window by itself.

**Why one folder?** The app saves your settings (position, size, opacity, shortcuts) in a file called
`settings.json` inside the **MaplestoryTracker** folder. Keeping the app in that one folder, and updating it in the
same place, means your settings are never lost.

**Using it:** click **Start** to begin counting, **Pause** to stop the clock, **Reset** to start over.
Drag the overlay to move it, drag its top-right corner to resize it. The cog opens the settings (opacity,
keyboard shortcuts, release notes). The app also has an icon next to the clock (maybe under the **^** arrow):
right-click it for Show overlay / Settings / Exit.

## Updating to a new version
1. Close the app (X on the overlay, or Exit in the tray icon's menu).
2. Download the new zip, right-click it → **Extract All…** → **Browse…**, pick the **same place** as before
   (e.g. Documents) and click **Extract**, so it goes into the same **MaplestoryTracker** folder.
3. When Windows asks, choose **Replace the files in the destination**.

That's it: the app is updated and your settings are kept, because the zip doesn't contain a `settings.json`.

## If something goes wrong
| Problem | What to do |
|---|---|
| Your antivirus blocks or deletes it | Some antivirus programs dislike apps that read the screen. Add the app's folder to the antivirus exceptions. |
| The overlay says **can't read** | The EXP bar must be visible and not covered. Tell us your game window size (e.g. 1920x1080). |
| The overlay says **waiting for MapleStory** | The game isn't running, or its window title doesn't start with "MapleStory". |
| You can't find the overlay | Click the app's icon next to the clock. |
| "already running" message | The app is already open. Use its icon next to the clock (Exit), then start it again. |

## Linux (work in progress)
**The Linux version is still a work in progress:** it hasn't been tested on a real Linux PC yet, so expect rough edges,
and please report what does or doesn't work.

Unzip it, then in a terminal in the **MaplestoryTracker** folder: `chmod +x MaplestoryTracker` once, and
`./MaplestoryTracker` to run it. Settings are saved in that folder too; to update, unzip the new version over it.
Needs an X11 desktop (or the game running through XWayland, as Wine/Proton do). Full details: `README.txt` in the zip.

## Please note
MaplestoryTracker is a fan-made tool, not made or approved by the makers of MapleStory. It only reads what is on your
screen, but using any third-party tool is at your own risk under the game's rules.
