# MatrixOS updates

**Latest release: MatrixOS v0.0.20**

[Download the complete offline USB package](https://github.com/relentlesspoetry-coder/PS2-MatrixOS-Updates/releases/download/v0.0.20/MatrixOS-0.0.20-Offline-USB.zip) · [Start guide](https://github.com/relentlesspoetry-coder/PS2-MatrixOS-Updates/releases/download/v0.0.20/MatrixOS-0.0.20-START.txt) · [Latest release and checksums](https://github.com/relentlesspoetry-coder/PS2-MatrixOS-Updates/releases/latest)

Extract the package and copy **MatrixOS-USB-Offline-0.0.20** to a FAT32 USB root. In LaunchELF run `mass:/MatrixOS-USB-Offline-0.0.20/MATRIXOS-SETUP.ELF`. **Triangle** copies missing matching front covers to the internal HDD; review and confirm with **Cross**. Ethernet is unnecessary. Existing games, covers, saves and HDD boot files are kept; repeat copies skip finished covers. The catalog includes 10,189 exact-ID fronts, with matching dependent on the game's edition and serial.

**Cross** at the setup menu is the separate spare-card installer. Keep the original boot card removed and the recognized MatrixOS spare in slot 2. The installer adds MATRIXOS20, keeps prior runtime folders, verifies files, then changes only that spare's generated startup target after on-console confirmation. Unknown/custom setups or insufficient space stop the operation; no formatting or deletion is offered. Follow the included guide.

## New in v0.0.20

- Faster full-detail cover browsing: a shared 32-cover RAM cache, idle read-ahead of adjacent rows and cached uploads without another storage-worker handoff.
- Independent per-game RAW cheat selections and video/field settings.
- Start + Select remains the held return-to-Games shortcut.
- Optional experimental offline achievement monitoring with permanent records saved on controlled return.

In the generated emulator comparison, a preloaded next-row wait fell from 1.20 s to 0.10 s and returning to the previous row from 0.60 s to 0.10 s. Those moves needed no foreground HDD reads, with full-detail texture samples unchanged. These are emulator timings with a 100 ms polling interval, not physical-console guarantees. Uncached pages still require storage reads.

Experimental achievements are disabled at ordinary cold boot and require explicit opt-in plus separately prepared hash-matched rules. Current gameplay capacity is 16 rules; there are no bundled retail sets or official account submissions. Powering off before returning can lose unsaved session unlocks. Trophy browsing, notifications, full-set capacity and retail/physical-console validation remain pending.

## Signed updates and source

Settings → Updates checks signed public GitHub metadata over certificate-verified HTTPS. New runtime files target only the running marked spare; the previous version remains available. The offline USB method works without Ethernet. `stable.txt` and `stable.sig` are the console update feed.

Release assets include corresponding source, pinned dependency archives, licensing records and checksums. The development repository and its history remain private. Artwork belongs to its respective owners. No games, console firmware, private signing keys or GitHub credentials are distributed. Publishing or downloading a package does not access your PS2 storage.

Validation: 212 Python tests, five host C programs, reproducible native builds, two game-return cycles, fresh-start journal reload, signed additive update/tamper checks, and offline cover copy/resume/review checks on generated storage. Physical-console and retail-game compatibility still require testing.
