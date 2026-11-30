# Azimuth Digital

**Free show playback for Windows, Mac and Linux.** Preview, Program, Take: the playback
workflow you already know, built on Chrome's hardware video engine.

## Download

| | |
|---|---|
| **Windows** | **[Azimuth-Digital-Setup.exe](https://github.com/deadsound/Azimuth-Digital-Releases/releases/latest/download/Azimuth-Digital-Setup.exe)**: the installer (Windows 10 or 11, 64-bit) |
| **Mac** | **[Azimuth-Digital.dmg](https://github.com/deadsound/Azimuth-Digital-Releases/releases/latest/download/Azimuth-Digital.dmg)**: the app (Apple silicon, macOS 15 or later) |
| **Linux**, an Intel Mac, or Windows without installing | **[Azimuth-Digital.zip](https://github.com/deadsound/Azimuth-Digital-Releases/releases/latest/download/Azimuth-Digital.zip)**: everything in one folder to unzip anywhere |

Also in every [release](https://github.com/deadsound/Azimuth-Digital-Releases/releases/latest):

| File | What it is |
|---|---|
| [Azimuth-Digital-Quick-Start.pdf](https://github.com/deadsound/Azimuth-Digital-Releases/releases/latest/download/Azimuth-Digital-Quick-Start.pdf) | From download to your first take in ten minutes |
| [Azimuth-Digital-User-Manual.pdf](https://github.com/deadsound/Azimuth-Digital-Releases/releases/latest/download/Azimuth-Digital-User-Manual.pdf) | Everything, with pictures |
| [Azimuth-Test-Clips.zip](https://github.com/deadsound/Azimuth-Digital-Releases/releases/latest/download/Azimuth-Test-Clips.zip) | Test clips: frame counters, 4K, HEVC, loops, a still, ProRes to convert |
| [Azimuth-Companion-Module.tgz](https://github.com/deadsound/Azimuth-Digital-Releases/releases/latest/download/Azimuth-Companion-Module.tgz) | Bitfocus Companion module with tally, clip names and time left (also in every download) |

## What it does

- **Simple.** Install, run, pick your projector, add clips. One screen: Preview,
  Program, Take and the playlist. No license keys, no dongles.
- **The workflow you already trust.** Preview in blue, Program in red, Take on
  Enter; signed durations (negative = dissolve, 0 = cut, positive = delay);
  Loop, Freeze and Link; PlaybackPro-style keyboard shortcuts and TCP/UDP
  commands, so existing Companion buttons keep working. OSC for QLab and consoles.
- **Modern codecs at full quality.** H.264, HEVC up to 4K and 10-bit, VP9 with
  transparency, and AV1, decoded in hardware on the graphics card where it
  supports them. ProRes and DNxHD convert in one click on the graphics card's
  encoder; originals are never touched.
- **Its own render engine.** With the GPU renderer switched on, Azimuth draws
  every frame itself with WebGPU: dissolves, fades, levels and geometry on the
  graphics card.
- **Confidence everywhere.** Live Preview and Program pictures on the operator
  screen, a view-only monitor page with countdown for any phone or tablet on
  the network, audio meters, and computer load at a glance.
- **Free.**

## Requirements

- **Windows 10 or 11 (64-bit)** with Google Chrome (or Microsoft Edge). A
  graphics card with hardware HEVC decoding is recommended for 4K.
- **Mac:** an Apple silicon Mac (M1 or later) with macOS 15 Sequoia or later
  and Google Chrome, for the app. On an Intel Mac or macOS 14, use the zip:
  its *Start Azimuth (Mac).command* offers to download the Node.js it needs
  into the Azimuth folder the first time.
- **Linux** (Ubuntu 22.04 or later; other distributions too): the zip, with
  Google Chrome (or Chromium). Converting files needs ffmpeg
  (`sudo apt install ffmpeg`).

## Start

1. **Windows:** run **Azimuth-Digital-Setup.exe**. It installs Azimuth for
   you alone, with no administrator password, in your own
   *AppData\Local\Programs* folder unless you choose another one (Azimuth
   keeps its shows, media and settings in that folder). **Finish** starts it;
   later, the Start menu does. If Windows says *Windows protected your PC*,
   click **More info**, then **Run anyway**: Windows asks that of new
   programs it has not seen often yet, even signed ones.

   **Mac:** open **Azimuth-Digital.dmg**, drag **Azimuth Digital** onto
   **Applications**, then open it from Applications. The first time, macOS
   asks whether to open an app downloaded from the Internet: click **Open**.
   The app is signed and notarized by Apple. Azimuth keeps your shows, media
   and settings in the **Azimuth** folder in your home folder.
2. The operator screen opens in Chrome. Azimuth's icon sits in the
   notification area on Windows (in the Dock and the menu bar on a Mac):
   it opens the output, the Azimuth folder and the logs, and quits.
3. **Settings** › **Output** › **Detect displays** › **Fullscreen output here** on your
   projector, then **Add clips…**. The quick start guide walks through the rest.

### The zip

Unzip **Azimuth-Digital.zip** anywhere, for example to the Desktop; nothing is
installed. Then double-click **Azimuth Digital.exe** (Windows),
*Start Azimuth (Mac).command* (Mac) or run *Start Azimuth (Linux).sh* (Linux,
see below).

**First start on a Mac (the zip).** The start script is not signed with Apple,
so the first time (and after an update you install by hand) macOS asks you to
allow it once:

1. macOS says *Apple could not verify "Start Azimuth (Mac).command" is free of
   malware*. Click **Done** (not Move to Trash).
2. Apple menu › **System Settings** › **Privacy & Security**, scroll down to
   **Security** and click **Open Anyway** beside the blocked script.

   <img src="img/mac-open-anyway.png" width="420" alt="Privacy & Security: the start script was blocked, with the Open Anyway button">
3. Click **Open Anyway** again and confirm with your password or Touch ID.
   Azimuth starts in a Terminal window; keep it open during the show.
   If macOS says instead *Sandbox is not allowed to open documents in
   Terminal*, click OK and double-click the script again: it is allowed now.

If macOS says instead that you do not have permission to open the script, open
**Terminal**, type `bash ` (with a space), drag the script into the window and
press Return.

**Start on Linux.** Open a terminal in the Azimuth folder and run `./"Start Azimuth (Linux).sh"`
(or in Files: right-click it › **Run as a Program**). Keep its window open
during the show; closing it stops Azimuth. Google Chrome plays H.264 and
HEVC; Chromium plays what your distribution built it with. If the script says
it is not executable (some unzip programs drop that), run
`bash "Start Azimuth (Linux).sh"` instead.

## Updating

From 0.7.1 on, Azimuth updates itself when you ask it to: a small **available**
button appears at the top of the operator screen when a new version is out;
click it, then **Install and restart** (the installed Windows version, the Mac
app and the zip alike). It checks the new version's signature, installs it
while Program is clear, restarts in a few seconds, and keeps your shows, media
and settings. The version before is kept for 30 days: Settings › Info ›
Updates › **Go back**.

**From the zip to the installer or the app.** Windows: quit Azimuth and run
the installer; choose the zip's folder as the folder to install in, and your
shows, media and settings stay where they are. Mac: quit Azimuth (close its
Terminal window), install the app and open it once, then copy `Shows` (and
`Media`, `config.json` and `tools`, if you like) from the old folder into the
**Azimuth** folder in your home folder.

**From 0.7.0, by hand:** quit Azimuth and unzip the new version over the old
folder. On a Mac (or Linux, if you prefer), unzip it as a new folder and move `Media`, `Shows`,
`config.json` and `tools` from the old folder into it. Don't replace the old
folder with the new one in Finder: that throws your shows away.

## Help

Press **F1** (or **Help**) in Azimuth for the manual.

Found a bug? **[Report it here](https://github.com/deadsound/Azimuth-Digital-Releases/issues/new?template=bug_report.yml)**.
The form asks for your Azimuth version, computer and graphics card, and the day's
log file from the Logs folder. For questions and ideas,
[open an issue](https://github.com/deadsound/Azimuth-Digital-Releases/issues/new).

---

## License

Azimuth Digital is free to use on any number of computers, including for paid
and commercial shows. Please share the link to this page rather than the
download itself, so everyone gets the current version. It comes with no
warranty: test your show and keep a backup. The full terms are in
[LICENSE.txt](LICENSE.txt), which is also in the download.

PlaybackPro is a trademark of DT Videolabs;
Azimuth Digital is independent and not affiliated with DT Videolabs. Chrome is
a trademark of Google LLC.
