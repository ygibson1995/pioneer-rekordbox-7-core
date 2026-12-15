<h1 align="center">Pioneer Rekordbox 7 Core - DJ Library and Performance Software on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-8957e5?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Pioneer Rekordbox 7 Core - rekordbox download, DJ library software, beat grid analysis, hot cue manager, USB export</i></p>

<p align="center"><img src="./assets/cover.png" alt="Pioneer Rekordbox 7 Core on Windows, reference page banner" width="100%"></p>

<h2 align="center">Open the Setup Guide</h2>

<p align="center">
  <a href="https://ygibson1995.github.io/pioneer-rekordbox-7-core/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added a beat grid alignment assistant that refits track grids after tempo analysis inside the Analyze Tracks workflow.
* Fixed hot cue and memory cue exports that dropped points past the 8th cue when writing to FAT32 USB media.
* Improved library scan speed on playlists larger than 50,000 tracks by caching waveform and key metadata between sessions.
* Removed the legacy XML-only import path; rekordbox xml files now convert into the collection database directly from Preferences, Library.
* Updated the USB export device detection library, so mounted drives reappear without restarting the application.

## Recent releases

| Version | Date | Highlights |
|---|---|---|
| 7.1.4 | 2026-02-10 | Grid alignment assistant, faster large library scan, USB cue export fix |
| 7.1.3 | 2026-01-22 | Waveform cache persistence, key detection accuracy, device refresh fix |
| 7.1.2 | 2025-12-18 | XML import path removed, playlist sync fixes, analysis queue stability |
| 7.1.1 | 2025-11-30 | Tempo analysis fixes, hot cue color persistence, browser column widths |
| 7.1.0 | 2025-11-12 | New performance view, library database format update, USB export rewrite |

## Core features

* Analyze beat grids, tempo, and musical key for imported tracks in batch or on demand.
* Manage hot cues and memory cues per track, with color coding carried into performance views.
* Export collections, playlists, and cue points to USB media formatted for CDJ and media player decks.
* Maintain a single library database across playlists, smart lists, and history, with tag, rating, and comment fields.
* Browse and preview tracks in a waveform browser with adjustable zoom and cue point markers.
* Sync playlists between local collections and exported USB devices, with change detection per drive.
* Record sets and reload history playlists for review after a performance.

## Migration from previous versions

Rekordbox 7 moves the collection into a new database format, so a 6.x library is converted on first launch and cannot be reopened by 6.x once converted. rekordbox xml is no longer read as an import source, preferences moved from the per-user AppData folder into a consolidated Rekordbox 7 directory, and the old MIDI mapping profiles are retired in favor of the current mapping format.

Before upgrading, back up your 6.x collection and rekordbox xml exports to a separate drive, then install version 7 and let the conversion run to completion without closing the application. Afterwards, open Preferences, Library to confirm the converted collection and cue points, re-import any XML material through the library import, and rebuild USB export devices from scratch rather than reusing drives written by 6.x.

## FAQ

### Can I keep using my existing USB drives after upgrading?

Yes, but drives written by 6.x should be re-exported from the converted 7.x collection. The export format changes cue point metadata, so an untouched 6.x drive will not reflect edits made after conversion.

### Where did my MIDI mappings go?

MIDI mapping profiles from 6.x are not carried over. Recreate mappings in Preferences, Controller, or import a mapping file written for version 7.
​
### Does the conversion overwrite my 6.x library?

No. The 6.x files remain on disk until you remove them, but the converted database is the one rekordbox 7 reads. Keep a backup before the first launch in case you need to roll back.

### Why does track analysis take a while after the upgrade?

The first launch after conversion rebuilds waveform and beat grid data for the whole collection. Analysis runs in the background and is cached, so subsequent launches and library scans are much faster.

## Notes

Pioneer, rekordbox, and CDJ are trademarks of their respective owners. Pioneer Rekordbox 7 Core is distributed as a Windows desktop application, and feature availability follows the official releases published by the vendor.

<!-- m:1b1fdb0a9d -->

