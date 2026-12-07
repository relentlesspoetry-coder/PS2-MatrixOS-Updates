# MatrixOS updates

**v0.0.22 adds Update → Online / Offline to the main menu.**

[Download the software Update USB package](https://github.com/relentlesspoetry-coder/PS2-MatrixOS-Updates/releases/download/v0.0.22/MatrixOS-0.0.22-Update-USB.zip) · [Complete setup + covers](https://github.com/relentlesspoetry-coder/PS2-MatrixOS-Updates/releases/download/v0.0.22/MatrixOS-0.0.22-Offline-USB.zip) · [Start guide](MatrixOS-0.0.22-START.txt) · [Release, checksums and corresponding source](https://github.com/relentlesspoetry-coder/PS2-MatrixOS-Updates/releases/tag/v0.0.22)

The USB ZIPs contain **only the ready-to-copy MatrixOS folder**. Source,
validation reports and checksums are separate downloads. Older uploaded ZIPs
have been taken down. Program binaries and the signed update feed are unchanged.

For the first upgrade from v0.0.21, extract the ZIP and copy
`MatrixOS-USB-Offline-0.0.22` to the USB root. Open MatrixOS **Apps → USB drive →
MatrixOS-USB-Offline-0.0.22 → MATRIXOS-UPDATE.ELF**, select **Offline** and confirm.
It installs program files on the existing MatrixOS card and returns to Games.

After that, use the main-menu **Update** tab:
- **Online** checks and downloads the signed public GitHub release over Ethernet.
- **Offline** reads the complete extracted release folder from USB. No network is required.

Boot settings, game profiles, favourites, saved trophies, saves and other storage
are preserved by software updates. Keep power on during copying. Same-version
Offline installation can repair program files; older versions are refused.
No LaunchELF, R1 restart or card shuffle is required for a working marked setup.
A separate spare-card fresh-install/recovery utility remains in the full download.

The complete pack retains front covers and an additive USB-to-HDD artwork importer.
Software updates do not recopy artwork. Never delete files labelled corrupted data
in the Sony browser merely to update; homebrew folders may lack Sony save icons.

The development repository remains private. Corresponding source and emulator evidence are separate `.tar.gz` downloads.
Required third-party notices are kept in the USB folder’s `INSTALL/LEGAL.txt`. Physical PS2 testing
still depends on the user's console. Historical artwork/branding licensing
limitations are retained in LICENSE-STATUS.md; no general license is inferred.
