<div align="center">

# Celosia NX — Russian Language Guide

**A practical guide to running _Shadow of the Colossus_ with Russian text through Celosia NX on Nintendo Switch.**

[Русская версия](README.ru.md) · [Technical test report](TEST-REPORT.md) · [Disclaimer](DISCLAIMER.md)

</div>

---

## Overview

Russian text works in Celosia NX by replacing the English `NICO.DAT` in the Celosia NX assets folder with the corresponding file from the Russian NTSC-U release.

The procedure has been successfully tested on Nintendo Switch V2 (Mariko): Celosia NX launched and displayed Russian text/subtitles.

## Requirements

- Celosia NX installed on the Switch.
- The Russian NTSC release of _Shadow of the Colossus_, identified as **NoRG `RUS-02706-B/C`**.
- A computer and an SD card reader.

The release is commonly labelled `Shadow of the Colossus [RUS NTSC]`. The exact title can be used to identify it in retro-gaming and game-translation communities, including torrent catalogues. Check the image checksum below to verify the correct release; filenames alone are not sufficient.

This repository contains documentation and verification data only. The game image and translated game files are not hosted here.

## Installation

1. Launch Celosia NX once to create its assets folder on the SD card.
2. Open this folder on the SD card:
   `switch/celosia_nx/assets/`
3. Find the existing `NICO.DAT` and create a backup. For example, rename it to:
   `NICO.DAT.english-backup`
4. On a computer, open the Russian NTSC game image and extract the file named `NICO.DAT`. 7-Zip can be used for extraction.
5. Copy the extracted Russian `NICO.DAT` into:
   `switch/celosia_nx/assets/`
   The filename must be exactly `NICO.DAT`.
6. Return the SD card to the Switch and launch Celosia NX.

The game should now display Russian text.

### Restoring the original file

Remove the replacement file and rename `NICO.DAT.english-backup` back to `NICO.DAT`.

### Notes

- Replace `NICO.DAT`; do not rename it to `LANG.PAK`.
- Do not copy the entire ISO to the Switch.
- Keep the original file as a backup.

## Using the Russian image during the initial Celosia NX installation

The installer may be able to extract the required data directly from the Russian image, potentially eliminating the manual replacement step. This route has not yet been tested. The manual `NICO.DAT` replacement described above is the confirmed method.

## Voice acting

The Russian release provides translated text/subtitles. Spoken dialogue remains in the game's original fictional language; Russian voice acting is not included.

## Verified checksums

The tested image matched the NoRG `RUS-02706-B/C` reference:

```text
ISO MD5
942D99F722B6C6313B1B9630F9A2E50A
```

Extracted Russian `NICO.DAT`:

```text
Size:   2,667,340,678 bytes
SHA256: DA9325E95CE05F82D47DF76E6813FAC89F6B4096CAF5AE9E608517EE4EB3846E
```

The first 139,746 bytes of the Russian and English files are identical. The replacement was tested in-game, where Russian text appeared as expected. See [TEST-REPORT.md](TEST-REPORT.md) for technical details.

## Compatibility

The procedure replaces a game data file in the Celosia NX assets folder and does not rely on a Mariko-specific feature. It is expected to work on other Switch models that support Celosia NX. The documented hands-on test was performed on Switch V2 (Mariko).

---

<div align="center">

**Unofficial community documentation · No game files included**

</div>
