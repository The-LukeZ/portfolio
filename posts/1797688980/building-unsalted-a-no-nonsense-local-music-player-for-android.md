---
title: 'Building Unsalted: A No-Nonsense Local Music Player for Android'
date: 2026-12-19T15:03:00+01:00
summary: How I built Unsalted, an offline-only Android music player, with Claude Code and Antigravity to replace Xiaomi's ad-ridden stock player and fix Spotify's disappearing queue history.
project: unsalted
image: null
draft: false
updated: 2026-12-19T15:11:48+01:00
---

I have a bunch of music stored locally on my phone and just wanted to "hit play". The built-in Xiaomi Music player made that harder than it should be. It's packed with ads, bloated with stuff I don't need, and the UI is a pain to use.

So I built my own: **[Unsalted](https://unsalted.thelukez.com/download/)**

## Why I built it

I took visual inspiration from Spotify (dark-first, clean lists, and a Now Playing screen tinted by the current album art) and fixed the things that annoyed me:

- **No ads, no bloat, no internet:** Unsalted is strictly for local files. It doesn't even have the `INTERNET` permission, and our CI checks the merged release manifest to make sure no library sneaks it in.
- **A "Back" button that respects your queue:** In Spotify, if you manually queue a song, listen to it, and then hit **Back** on the next track, the queued song is just gone. _Poof._ In Unsalted, manually queued songs stay in your history, so Back brings them back.
- **Fixing messy tags safely:** A lot of my files had missing or broken metadata. Unsalted has a tag and cover-art editor that writes changes directly into the files, so fixes stick even if I share a track. Every write goes through a backup-and-verify flow so nothing gets corrupted.
- **Quick equalizer and reliable playback:** Spotify needs at least 3 taps and scrolling a bunch to access the equalizer. In Unsalted, it is two taps directly in the player.
- **Customization of the navigation:** The tabs in the navigation can be reordered so one can decide which opens first.

## How I built it

I built it with Claude Code and Antigravity. Before writing any code, I wrote a spec covering the architecture, milestones, and strict anti-goals, like never touching the network and never risking audio file loss during tag edits.

Under the hood, it's native Android all the way down:

- **UI:** Kotlin, Jetpack Compose, and Material 3, with custom album-art color extraction.
- **Playback:** AndroidX Media3 (`ExoPlayer` & `MediaLibraryService`). The UI talks to the player only through `MediaController`, which keeps background playback and lock-screen controls stable and leaves the app ready for Android Auto.
- **Library and state:** MediaStore feeds an incremental sync into a local Room database. Room is the single source of truth for the UI, so even large libraries load instantly.
- **Tag editing:** JAudioTagger, running through a safe-write pipeline. It edits a copy in cache, verifies that the tags and audio duration match, and keeps a backup until the write succeeds.

## What's next

Unsalted is already available for install. Next up are quality-of-life improvements, a few visual upgrades, and a Play Store release, so you won't have to sideload APKs to keep it updated. That might take a bit though as I need 12 testers who need to manually register/join...

In the meantime, you can grab the [signed APK](https://unsalted.thelukez.com/download/) or check out the source on [GitHub](https://github.com/The-LukeZ/unsalted).
