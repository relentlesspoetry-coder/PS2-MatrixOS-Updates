# MatrixOS public updates

## v0.0.21 installer fix 1

The original installer could report PS2BBL/XCONFIG.INI as a folder even when it was a regular file. The corrected installer uses directory-entry attributes. A real folder collision still stops without deleting anything. Dashboard/game binaries remain v0.0.21.

[Small one-file USB patch](https://github.com/relentlesspoetry-coder/PS2-MatrixOS-Updates/releases/download/v0.0.21-installer-fix1/MatrixOS-0.0.21-Installer-Fix.zip) · [Complete corrected offline USB package](https://github.com/relentlesspoetry-coder/PS2-MatrixOS-Updates/releases/download/v0.0.21-installer-fix1/MatrixOS-0.0.21-Offline-USB-Installer-Fix.zip)

Already have the .21 USB folder? Extract the small patch on your PC and replace only **KELFBinder.lua** inside your USB's **MatrixOS-USB-Offline-0.0.21/INSTALL/** folder. Keep the other USB files. Run **MATRIXOS-SETUP.ELF** again and select **Update version**. Spare card in slot 2; your working original may stay in slot 1.

For a new download, extract the complete corrected ZIP and copy only **MatrixOS-USB-Offline-0.0.21** to the USB root. The menu offers **Install fresh** or **Update version**. Only program-manifest files are replaced; game saves/settings remain. No formatting or recursive deletion is provided. The offline copier adds missing HDD front covers while preserving existing files.

The actual pinned helper and real 51-file payload passed read-only preflight on a generated virtual card after reproducing the original directory-test error. Host checks also cover fresh/update operation with the broken predicate forced true and refusal of a genuine directory at the config path. Physical-console installation still needs user testing.

The .21 runtime provides search/favourites, scrolling controls and adaptive cover read-ahead, cached title layout, saved local trophy browsing and USB Apps fixes. Quiet menu effects remain; music stays off. Experimental trophy monitoring remains opt-in and limited to 16 prepared rules per session, without official account awards or bundled retail sets.

Development history remains private. Releases include corresponding source, dependency sources, checksums and licensing/provenance records. The signed runtime feed stays at v0.0.21 because this patch changes only the USB installer script.
