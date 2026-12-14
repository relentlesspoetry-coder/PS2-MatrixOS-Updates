# MatrixOS for PlayStation 2

MatrixOS is a dashboard for browsing and launching PS2 and PS1 games from an internal HDD. It offers per-game settings, Classic and Radial themes, and offline trophy tracking for supported PS2 games.

## Downloads

| Channel | Download | Details |
| --- | --- | --- |
| Fresh card preview | [v0.1.60 First Install](https://github.com/relentlesspoetry-coder/PS2-MatrixOS-Updates/releases/download/v0.1.60-first-install-preview/MatrixOS-0.1.60-First-Install.zip) | [SCPH-50001 only · requirements and steps](docs/releases/0.1.60-first-install.md) |
| USB update prerelease | [**v0.1.60**](https://github.com/relentlesspoetry-coder/PS2-MatrixOS-Updates/releases/download/v0.1.60/MatrixOS-0.1.60-USB-Offline-Update.zip) | [Release notes, checksums and Gen2 recovery](https://github.com/relentlesspoetry-coder/PS2-MatrixOS-Updates/releases/tag/v0.1.60) |
| Stable and online | [v0.1.28](https://github.com/relentlesspoetry-coder/PS2-MatrixOS-Updates/releases/download/v0.1.28/MatrixOS-0.1.28-USB-Offline-Update.zip) | [Release notes and checksums](https://github.com/relentlesspoetry-coder/PS2-MatrixOS-Updates/releases/tag/v0.1.28) |

**v0.1.60** adds Home cover caching, game history, collections, per-disc trophy diagnostics and shared PS1 save checks. [See all 32 checkpoints](docs/development/0.1.60.md).

To update an existing installation with the signed prerelease, back up your card and saves, use a spare card and select **Update → Offline**. Physical PS2 gameplay and return testing are pending. **Update → Online** remains on v0.1.28.

## What changed in v0.1.28

Cached covers now appear sooner when scrolling, and contiguous HDD artwork uses fewer reads. This update includes card recovery safeguards and the Evergrace tracker fix. [Release notes](docs/releases/0.1.28.md)

## Screenshots from PS2 hardware

![MatrixOS v0.0.91 Classic Home with Resume Games, patch notes, recent trophy badges, and USB apps](docs/screenshots/v0.0.91/classic-home.png)

| Games library | Game Preview |
| --- | --- |
| ![PS2 game library with Metal Gear Solid 3: Subsistence selected](docs/screenshots/v0.0.91/ps2-library.png) | ![God of War Game Preview with options and recent unlocks](docs/screenshots/v0.0.91/ps2-preview.png) |

[View all eight screenshots](docs/SCREENSHOTS.md), including Resume Games, Patch notes, PS1 browsing, and Favorites.

## Install or update

- **Online update** — Select **Update → Online** on a PS2 connected by Ethernet.
- **USB update** — Extract the USB update ZIP to the drive root. Keep the folder intact and choose **Update → Offline**. Leave power on until installation finishes.
- **New card** — Use the [v0.1.60 first-install preview](https://github.com/relentlesspoetry-coder/PS2-MatrixOS-Updates/releases/tag/v0.1.60-first-install-preview) only on SCPH-50001 with an empty, formatted 8 MB MagicGate card in slot 2. A working homebrew launcher is required once. [Read the setup and recovery steps](docs/releases/0.1.60-first-install.md). Physical testing is pending.
- **Gen2** — The PC installer requires an existing bootable 8 MiB PS2 card image.

## Offline trophies

Choose **Native Offline** in PS2 Game Preview. Enable Controller Return and leave Mode 3 off. Matching trophy rules must be installed on the game HDD. Hold **Start + Select** to check trophies in supported games. Choose **Return to MatrixOS** and wait for the save confirmation before powering off.

[Release history](docs/releases/README.md) · [All downloads](https://github.com/relentlesspoetry-coder/PS2-MatrixOS-Updates/releases)
