# SnagDL

Windows front end for yt-dlp in one AutoHotkey v2 script, `SnagDL.ahk`. It shows a video's formats and the
estimated size before downloading. It fetches its own yt-dlp, ffmpeg/ffprobe and Node.js ("Get Tools") into its
own folder, and updates itself from this repo's GitHub releases.

## Build

- Run `SnagDL.ahk` with AutoHotkey v2 to test it. `.\publish.ps1` builds `artifacts\publish\SnagDL.exe` (Ahk2Exe on
  the 64-bit v2 base) and `artifacts\installer\SnagDL-Setup-<version>.exe` (Inno Setup 6, `installer\SnagDL.iss`),
  then writes `artifacts\SHA256SUMS.txt`. `-SkipInstaller` builds only the exe.
- The version is set once, in `AppVersion := "x.y.z"` at the top of `SnagDL.ahk`. The `;@Ahk2Exe-Let` line directly
  under it stamps the exe, and `publish.ps1` fails if the two disagree. Keep them next to each other.
- Commits for a release are titled `SnagDL x.y.z: <what changed>`.

## Releases and updates

The updater reads `releases/latest`, so every release needs: tag `v<version>` matching `AppVersion`, published
(not a draft or pre-release), with `SnagDL.exe`, `SnagDL-Setup-<version>.exe` and `SHA256SUMS.txt` listing both.
An update whose file isn't in the sums, or doesn't match, is refused: releases aren't code-signed, so the hash
check is the only protection. Installed copies (found by the installer's uninstall key) update through the
installer and portable copies swap the exe. When run as a script, the user is sent to the release page instead.

This is the original updater. MergeTool, SheetSplit and CSVSweep carry a ported copy in their `Updates` section.
Port fixes to the update logic across in both directions.

## Decisions to keep

- **MIT licence.** yt-dlp (Unlicense), ffmpeg (the BtbN GPL build) and Node.js are downloaded at run time and never
  bundled or committed. That keeps the repo MIT. They're git-ignored; keep it that way.
- `SnagDL.exe` embeds the AutoHotkey interpreter (GPLv2). `THIRD-PARTY-NOTICES.txt` (the notice plus the
  GPLv2 text) is in the repo root and the installer copies it beside `LICENSE.txt`. Keep both; the app's own
  code stays MIT. Attach the file to every release too: it is the portable exe's only copy, and the
  About box (tray menu > About SnagDL) points to it.
- Never change the installer's `AppId`: it is how upgrades find the existing install, and the app reads it too.
- Installed per user (`PrivilegesRequired=lowest`) because the app writes its tools and log beside its own exe.
  No UAC prompt.
- "Update yt-dlp" uses the nightly channel: YouTube extractor fixes reach it well before stable.
- Nothing may replace `yt-dlp.exe` while a download, probe or tools job holds it open. Windows blocks the write.
- Cancelling kills the whole process tree. yt-dlp is a child of cmd.exe and holds the socket.
- Cookies make yt-dlp sign in as the user's own account, so the first cookie pick in a run asks first. Fetch info
  uses the same cookies as the download, so age-restricted videos don't pass one and fail the other.
- Size estimates are a guide, not yt-dlp's real format choice. Inexact ones are shown with a leading `~`. MP4 mode
  prefers h264/m4a through `-S`, so a video without them still downloads instead of failing.
- yt-dlp's YouTube solver needs Node 22 or later. A `node.exe` beside the script wins; one on PATH counts only if
  it is new enough.
- The helper scripts (tool fetch, format probe, self-update) are embedded in `SnagDL.ahk` so a lone copy of the
  script still works. Keep them free of double quotes and backticks so they need no escaping.
- Known failures (rate limits, blocked streams, locked Chromium cookies) get a plain hint. Anything else shows
  yt-dlp's own message.

## Style

Comments and messages are plain and explain why. Line endings are CRLF for `.ahk`. Keep the README in step with
behaviour.
