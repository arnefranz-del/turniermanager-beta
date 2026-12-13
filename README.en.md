# Turniermanager

**Tournament management that understands poker.**

Poker tournament management for Windows and Mac, built from professional floor experience. The public beta brings together the clock, player counts, rebuys and re-entries, payouts and a separate player display.

[Website](https://poker-turniermanager.pages.dev/en/) · [Deutsch](README.md)

[Download for Mac — Apple Silicon and Intel](https://github.com/arnefranz-del/turniermanager-beta/releases/download/v0.10.0-beta.4/Turniermanager-0.10.0-beta.4-macos-universal.dmg) · [Download for Windows — x64](https://github.com/arnefranz-del/turniermanager-beta/releases/download/v0.10.0-beta.4/Turniermanager-0.10.0-beta.4-windows-x64-Setup.exe)

Free beta **0.10.0-beta.4**, released on 3 November 2026. Private and commercial evaluation is free, with no subscription or later payment obligation for this evaluation. Future versions may have different terms. [Full beta terms](BETA_TERMS.md).

Mac is ad-hoc signed and not notarized; Windows is unsigned. Your computer may show a security warning. Read the [installation guide](docs/INSTALLATION.en.md) before opening it. Keep protection enabled; do not bypass a malware or damaged-file warning.

## The player display

![Installed beta 4.3: German player display with the confirmed fourth Bubble rank.](images/player-display-de.png)

## The workspace

![Installed beta 4.3: German workspace showing a confirmed Bubble deal.](images/workspace-de.png)

Genuine German-language windows from the installed Mac package 0.9.0-beta.4.3, captured on 25 October 2026 with synthetic example data. The PNGs are unchanged. [Image origin and exact package mapping](checks/images-beta4-3.json).

## Available now

- Freezeout, Second Chance, Re-Entry and Rebuy, with an add-on where appropriate.
- Templates, blind structures, automatic level changes and scheduled breaks.
- Player counts, the entries and rebuys allowed by the format, and payout schedules.
- A separate player display with custom announcements.
- German and English, light and dark workspace modes, and dark green/gold or navy player displays.
- Local saving, deliberate review of saved states and separate backups.
- Direct tournament renaming, deletion of custom templates and protected bundled templates.
- Optional countdown and phase-change sounds, disabled by default.
- Confirmed Bubble deals with an explicitly labeled additional paid rank.

First practice run: edit and save a template, load the tournament, add players, check payouts and the player display, then start the clock. [Full help](https://poker-turniermanager.pages.dev/en/help/) · [Questions & answers](docs/FAQ.md).

## Pro roadmap

**Not included yet.**

- More tournament formats
- Players and seating
- Progressive knockouts
- Your event’s look
- A workspace that fits the job

Whether Pro is developed, and what it includes, depends on beta usage and feedback. Features, priorities and release dates are not committed.

[Pro roadmap on the website](https://poker-turniermanager.pages.dev/en/#pro)

## Tournament night guides

- [Plan a blind structure with starting stacks, levels and breaks](https://poker-turniermanager.pages.dev/en/guides/blind-structure/)
- [Rehearse the offline tournament clock and separate TV display](https://poker-turniermanager.pages.dev/en/guides/offline-poker-clock/)
- [Plan a poker tournament for 2–50 players](https://blindlevel-planer.pages.dev/en/) – calculate blinds, breaks and payouts, then share or print your schedule.
- [Check your chip set](https://blindlevel-planer.pages.dev/en/chips/) – enter your denominations and see how many chips are missing for each value.

## Feedback

**Private, no GitHub account:** [Send feedback by email](mailto:arnefranz@gmail.com?subject=Turniermanager%20%E2%80%94%20feedback). This opens your mail app; you send the message there. The [feedback page](https://poker-turniermanager.pages.dev/en/feedback/) has an address you can copy if no mail app is configured.

**Public, GitHub account required:** [Report a bug](https://github.com/arnefranz-del/turniermanager-beta/issues/new?template=bug.yml) · [Suggest an improvement](https://github.com/arnefranz-del/turniermanager-beta/issues/new?template=feedback.yml). General feedback needs only a message; version and operating system are optional.

Legal notices in the app: **About TurnierManager → Legal Information**. Feedback: **Settings → Application**. Logs and backups are not attached automatically. Do not publish real participant data, full backups or credentials. [Report security issues privately](SECURITY.md). Event support and response times are not guaranteed.

<details>
<summary>Technical details and checksums</summary>

Current installers, sizes and SHA-256 checksums are listed in the [release](https://github.com/arnefranz-del/turniermanager-beta/releases/tag/v0.10.0-beta.4) and [manifest](release-manifest.json). The build, actual DMG/NSIS payloads, offline legal texts and focused regressions were checked. No new native operating-system acceptance campaign was performed for this release; earlier evidence remains version-bound.

[Check scope and limits](checks/README.md) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Third-party sources](docs/THIRD_PARTY_SOURCES.md)

</details>

## Product documentation and rights

This repository contains product documentation, downloads and feedback. The app source remains private; it is not an open-source release of the app. Included third-party software keeps its rights: [notices](THIRD_PARTY_NOTICES.md) and [sources](docs/THIRD_PARTY_SOURCES.md).

Player profiles, check-in, seating, table balancing, PKO/bounties, satellites, remote control and synchronization between computers are not included. Each computer has its own local state.

[Impressum / Legal notice](https://poker-turniermanager.pages.dev/en/legal/).

Documentation updated: 3 November 2026. The release tag identifies public documentation and the manifest. The exact private package build source is recorded separately in the manifest.
