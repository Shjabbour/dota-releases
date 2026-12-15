# DotaSense — Dota 2 Timer App Releases

This public repository hosts release files for [DotaSense](https://dotasense.com/), a free Dota 2 timer app for Windows. Its core timing tools provide audio and visual reminder cues for camp stacks, runes, Roshan, Tormentor, siege creeps, and custom events.

**[Download and check the current Windows installer](https://dotasense.com/download/verify)**

## Start here

- [Explore the DotaSense timer app](https://dotasense.com/)
- [Use the manual browser timer without installing](https://dotasense.com/timer)
- [Use the reviewed Dota 2 timing reference (JSON and CSV)](https://dotasense.com/cheat-sheet)
- [Compare picks with the Dota 2 hero picker guide](https://dotasense.com/guides/hero-picker)
- [Track enemy spells with the cooldown tracker guide](https://dotasense.com/guides/cooldown-tracker)
- [Plan useful vision with the ward spots guide](https://dotasense.com/guides/warding)
- [Install the Windows app with Scoop](https://github.com/Shjabbour/scoop-dotasense)
- [Read the version history](https://dotasense.com/changelog)

## Set up the Windows app

- [Install or repair Dota 2 Game State Integration](https://dotasense.com/guides/game-state-integration)
- [Create recurring events and manual cooldown timers](https://dotasense.com/guides/custom-timers)
- [Configure the overlay for Borderless Window, hotkeys, and multiple monitors](https://dotasense.com/guides/overlay-setup)

## Before installing

The [Windows installer page](https://dotasense.com/download/verify) lists the approved version, filename, file size, publisher and SHA-256 checksum. Use the file checker on that page to compare your download on your device.

DotaSense for Windows requires 64-bit Windows 10 or 11. The [browser timer](https://dotasense.com/timer) works without installing anything. The always-on-top overlay, global hotkeys and optional Game State Integration clock sync require the Windows app.

Use Dota 2 in Borderless Window mode when you want the visual overlay above the game. Exclusive fullscreen can hide the overlay, although audio alerts and configured hotkeys remain separate.

## Downloads

Use **Download for Windows** on the [installer page](https://dotasense.com/download/verify) or select the matching version and filename in [GitHub Releases](https://github.com/Shjabbour/dota-releases/releases). After the file check, right-click the installer and open **Properties → Digital Signatures → Details**. Stop if Windows reports a missing or invalid signature, the publisher differs, or the file check fails.

### Install with Scoop

For a Scoop-managed installation, follow the [official DotaSense bucket instructions](https://github.com/Shjabbour/scoop-dotasense). Check the available package version against the Windows installer page before installing or updating. Use a single installation method to avoid duplicate copies.

## Safety boundary

The core timer does not read or modify protected game memory, inject code, or alter Dota 2 binaries. Optional match-aware setup can use Valve's local Game State Integration feed. DotaSense is an independent third-party project and is not affiliated with, sponsored by, or endorsed by Valve Corporation. Review current Valve and tournament rules before using third-party tools.

## Help and project information

- [Setup and safety FAQ](https://dotasense.com/faq)
- [Report a reproducible problem](https://dotasense.com/feedback?type=bug)
- [Privacy details](https://dotasense.com/privacy)
- [GitHub issue templates](https://github.com/Shjabbour/dota-releases/issues/new/choose)

The official [DotaSense website](https://dotasense.com/) covers setup, timing, privacy and release information.
