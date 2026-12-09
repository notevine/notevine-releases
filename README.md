<div align="center">

# Notevine

**A handwritten notes app for Android tablets, with pages and an infinite canvas.**

> **Pre-release software.** Notevine is in public beta, so expect rough edges. Keep copies of notes you can't lose. Notevine is provided as is, without warranty of any kind.

<a href="https://github.com/notevine/notevine-releases/releases"><b>Download Notevine</b></a>
<br>
<sub>Android 12 or newer, 64-bit ARM tablet, about 26 MB</sub>
<br>
<a href="https://notevine.github.io/notevine-releases/">Help guide</a> &nbsp;&nbsp; <a href="https://github.com/notevine/notevine-releases/issues/new/choose">Report a bug or send an idea</a>
<br>
<sub>Get an email for new builds: <b>Watch</b> → <b>Custom</b> → <b>Releases</b> at the top of this page.</sub>

[![Latest release](https://img.shields.io/github/v/release/notevine/notevine-releases?include_prereleases&label=latest&color=0166FE)](https://github.com/notevine/notevine-releases/releases)
![Android 12+](https://img.shields.io/badge/Android-12%2B-0166FE)
![Tablets, stylus first](https://img.shields.io/badge/tablets-stylus%20first-0166FE)
![No account, no ads](https://img.shields.io/badge/no%20account-no%20ads-0166FE)

<br>

<img src="docs/images/hero.webp" alt="Notevine public beta launch artwork with the Biology 101 notebook open on a tablet" width="100%">

</div>

## Why Notevine

Notevine combines structured **Pages view** with an **Infinite canvas** in the same notebook, with pro-grade brushes, Focus mode, and split view.

<table>
<tr>
<td width="50%" valign="top">
<img src="docs/images/infinite-canvas-notebook-overview.webp" alt="The Biology 101 notebook in Infinite Canvas view, with six page clusters around the notebook title"><br>
<b>Pages and infinite canvas</b><br>
Read pages in order or spread every page across one endless canvas with room to write between them. Switch views any time.
</td>
<td width="50%" valign="top">
<img src="docs/images/split-panes.webp" alt="Two parts of the same Biology 101 notebook open side by side in split view"><br>
<b>Split view</b><br>
Keep two notebooks open side by side, or view two different parts of the same notebook at once with live edits in both panes.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="docs/images/brush-library.webp" alt="Brush library with categories, live stroke preview, line style, size and opacity, and settings tabs"><br>
<b>Brush library and real ink</b><br>
Fountain pens, pencils, markers, paint, and calligraphy brushes with pressure, taper, grain, true behind-ink highlighters, and a movable favorites bar.
</td>
<td width="50%" valign="top">
<img src="docs/images/focus.webp" alt="Side-by-side comparison of the editor with Focus mode off and on"><br>
<b>Simple toolbar and Focus mode</b><br>
Start with the clean Simple preset or switch to Advanced. Tap the eye to hide side and bottom toolbars while you write.
</td>
</tr>
</table>

## Built for studying and deep work

<table>
<tr>
<td width="33%" valign="top">
<img src="docs/images/audio.webp" alt="Week 3 lecture playing with Audio Recall, highlighting linked writing in blue"><br>
<b>Audio Recall</b><br>
Record lectures while you write. Tap any word later to jump straight to what was being said when you wrote it.
</td>
<td width="33%" valign="top">
<img src="docs/images/calculator.webp" alt="Floating graphing calculator open over a notebook"><br>
<b>Calculator and equations</b><br>
Solve algebra, calculus, fractions, and graphs in a floating calculator, or insert editable equations and saved symbols.
</td>
<td width="33%" valign="top">
<img src="docs/images/migration-start.webp" alt="Import screen offering Goodnotes, Notability, Samsung Notes, Notewise, and OneNote"><br>
<b>Bring your notes</b><br>
Import notebooks from Goodnotes, Notability, Notewise, Samsung Notes, and OneNote, plus PDFs up to 5,000 pages.
</td>
</tr>
</table>

### More included

- **Document and ink layers.** Group pages into named clusters on the infinite canvas, and hide, lock, fade, or reorder ink layers from the Layers rail.
- **Custom paper and colors.** Ruled, grid, dot, isometric, music, or blank paper with adjustable pattern opacity, custom page colors, and an eyedropper.
- **Video and links.** Embed local videos or YouTube/Vimeo links on a page, and link objects to pages, sections, other notebooks, or websites.
- **AI assistant sidebar and Canvas LMS.** Open ChatGPT, Claude, or Gemini beside your notes with your own account (no API keys), or track upcoming Canvas assignments next to your class notebooks.
- **Offline library and search.** Organize folders, star favorite pages, search typed text, PDFs, and offline handwriting, and keep portable copies in a folder you choose.

## Install

1. Open the [releases page](https://github.com/notevine/notevine-releases/releases) on your tablet. In the newest release, tap the `.apk` file under **Assets**.
2. If Android blocks the install, tap **Settings** and turn on **Allow from this source**.
3. Go back, then tap **Install**.
4. Open Notevine and follow the four setup screens.

On Samsung tablets, the setting can be under **Settings, Security and privacy, More security settings, Install unknown apps**. If Auto Blocker stops the install, turn it off under **Settings, Security and privacy, Auto Blocker**. Install the app, then turn Auto Blocker on again.

### Check your download

Every release lists the APK's SHA-256 checksum in its release notes and in `releases.json`. On a computer, compare it with `certutil -hashfile Notevine-<version>.apk SHA256` (Windows) or `sha256sum Notevine-<version>.apk` (Mac, Linux).

Notevine builds from alpha 0.9.0 on are signed with the same release key. To check the signature, run `apksigner verify --print-certs` on the APK. The certificate SHA-256 digest should be:

```
a0cbebc47ea3ff2b90efaba801d6a2cb7ee10f1865f8b6cf67be1ed8d14ef1c2
```

## Help guide

[Open the Notevine Help site](https://notevine.github.io/notevine-releases/) for guides on getting started, writing and organizing notes, importing notebooks, and exporting your work.

## Updates

Notevine checks for a new version once a day. When one is out, a card shows what changed. Tap **Download now**, then **Install**.

To check yourself, open **Settings, Help and about** and tap **Check now**. Notevine checks the file before Android's installer opens. Your notebooks and settings stay.

Install over the old version. Do not uninstall first, because uninstalling deletes Notevine's private storage.

Turn off **Check once a day** under **Settings, Help and about** to stop the daily check. The app reads [releases.json](https://raw.githubusercontent.com/notevine/notevine-releases/main/releases.json) from this repository to find new versions.

## Requirements

- Android 12 or newer.
- A 64-bit ARM tablet.
- A stylus for the best experience. Finger input is available too.

## Frequently Asked Questions

**Is it free?** Yes. During public beta the app will remain free, with no ads or account requirements. Notevine will move to a OTP pricing model once it moves out of public beta.

**Is it Open Source?** No, Notevine is not currently open source. I do intend on open sourcing the core once it moves out of public beta. 

**Will my notes survive an update?** Yes. Notes stay after updates and even after app deletion. 

## Future plans

Drive Sync - Drive sync is currently working in alpha but is not currently in beta builds. It is currently read only. I am still polishing the implementation and also working on allowing write access as well. It will most likely release in beta 1.1

Widgets - Widgets will build off current audio and video embedding support. I plan on expanding it to include 3d diagrams / graphs among others. Requests for this would be greatly appreciated. 

Expanded Imports - Support for importing more formats

Feature Requests - Implementation of user requested features

## Support Notevine

Notevine is a passion project of mine designed to be the best handwritten notes app Android has to offer. I am its only developer. Tips on [Ko-fi](https://ko-fi.com/notevine) help fund its development. Tips don't unlock anything, and you don't need to give one to use the app.

## Privacy and support

Notevine has no account, no ads and no analytics. Read the [privacy policy](PRIVACY.md) for what leaves the tablet and when. For installing, backups and moving to a new tablet, read the [support guide](SUPPORT.md).

## Feedback

To report a bug or send an idea, use **Report a bug** or **Send feedback** in the app's **Settings, Help and about**, or [open an issue](https://github.com/notevine/notevine-releases/issues/new/choose). The app fills in your version and tablet for you. Reports are public, so leave out private information. To report a security problem privately, read [SECURITY.md](SECURITY.md). [CONTRIBUTING.md](CONTRIBUTING.md) explains how reports are handled.

## License

Copyright 2026 Notevine. All rights reserved. The app and its source code are not open source. You may download and use the released builds for personal use. You may not redistribute, modify or reverse engineer them.
