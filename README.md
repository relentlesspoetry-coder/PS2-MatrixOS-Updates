# MatrixOS updates

**Complete OFFLINE USB bundle:** [Download the offline USB bundle](https://github.com/relentlesspoetry-coder/PS2-MatrixOS-Updates/releases/download/v0.0.19/MatrixOS-0.0.19-Offline-USB.zip) (about 290 MB). All 10,189 available front covers are included; Ethernet is not required. Extract it and copy the complete **MatrixOS-USB-Offline-0.0.19** folder to the USB root. Launch `mass:/MatrixOS-USB-Offline-0.0.19/MATRIXOS-SETUP.ELF` in LaunchELF. If v0.0.19 is already installed, press **Triangle** for HDD cover copying, then **Cross** to confirm. This action preserves existing HDD files and boot settings and does not reinstall the card runtime. A repeat run keeps finished covers. The optional spare-card installer remains available as a separate explicit choice. The bundle includes stable v0.0.19, optimized covers, the tested importer, exact corresponding source and notices. Offline copy/resume, tamper rejection, full-catalog review and the actual installer-menu handoff passed with Ethernet disabled on generated emulator storage; physical-console confirmation remains pending.



Public install packages and signed Ethernet update metadata for PS2 MatrixOS. The development repository and its history remain private.

## Install v0.0.19

Download **MatrixOS-0.0.19-USB.zip** and the start guide from the [latest release](https://github.com/relentlesspoetry-coder/PS2-MatrixOS-Updates/releases/latest). Install this update once on your existing MatrixOS spare card using the included guarded setup. Keep your original working boot card safe. The package includes the native dashboard, loader, updater and 12 front covers.

After installation, connect Ethernet to your router, then open **Settings → Updates**. Choose **Download missing front covers to HDD** to add matching artwork in `MATRIXOS-COVERS/ART`; existing games, covers, saves and boot files are preserved. Future signed versions appear under **Check for MatrixOS updates**. Runtime updates target the marked running MatrixOS spare and retain the previous version. Space and configuration checks can stop an update safely. Follow the included guide.

The optional Complete-HDD-Front-Covers ZIP contains 10,189 display-sized front covers for offline use. Matching is by exact game serial and region, so not every edition has a usable cover. Artwork belongs to its respective owners. No games, console firmware, private keys or GitHub credentials are distributed.

## Verification and source

HTTPS certificate/hostname verification, signed metadata, bounded downloads and file hashes are checked by the native updater. Release assets include corresponding source, dependency notices and checksums. `stable.txt` and `stable.sig` are the console update feed. Do not modify the feed without the offline release signing key.

Native emulator checks passed for GitHub downloads, generated-card updates, additive cover writes, signature rejection and original-file preservation. Physical Ethernet, cold boot and retail-game compatibility require console testing. No user PS2 storage was accessed during development.
