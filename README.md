<div align="center">

# Celosia NX — Russian Language Guide

**How to get Russian text in _Shadow of the Colossus_ running through Celosia NX on Nintendo Switch.**

[Русская версия](README.ru.md) · [Technical test report](TEST-REPORT.md) · [Disclaimer](DISCLAIMER.md)

</div>

---

## What this guide does

The Russian translation works in Celosia NX. The setup is simple: replace the English `NICO.DAT` in the Celosia NX assets folder with the Russian one from the translated NTSC-U release.

We tested this on a Nintendo Switch V2 (Mariko), and the game launched with Russian text/subtitles.

## What you need

- Celosia NX installed on your Switch.
- The Russian NTSC release of _Shadow of the Colossus_ identified as **NoRG `RUS-02706-B/C`**.
- A computer and an SD card reader to extract and copy the file.

The release is easiest to identify by its exact label: `Shadow of the Colossus [RUS NTSC]`. It is discussed in retro-gaming and game-translation communities and may appear in torrent catalogues. Check the image checksum below before using an extracted file; filenames alone are not proof that you have the right release.

This repository contains instructions and verification data only. It does not host the game image or translated game files.

## Installation

1. Start Celosia NX once, so its asset folder is created on the SD card.
2. On the SD card, open:
   `switch/celosia_nx/assets/`
3. Find the existing `NICO.DAT` and make a backup. Rename it to something like:
   `NICO.DAT.english-backup`
4. On your computer, open the Russian NTSC game image and extract the file named `NICO.DAT`. 7-Zip can be used for this.
5. Copy the extracted Russian `NICO.DAT` into:
   `switch/celosia_nx/assets/`
   Make sure the filename is exactly `NICO.DAT`.
6. Put the SD card back into the Switch and launch Celosia NX.

That's it. The game should display Russian text.

### Restore the original file

Remove the replacement file and rename `NICO.DAT.english-backup` back to `NICO.DAT`.

### A couple of useful details

- Replace `NICO.DAT` — do not rename it to `LANG.PAK`.
- Do not copy the whole ISO to the Switch.
- Keep the original file as a backup.

## Can I use the Russian image during the initial Celosia NX installation?

Possibly. The installer may be able to extract the required data directly from the Russian image, which could save the manual replacement step. We have not tested that route yet, so the manual method above is the one known to work.

## What about the voice acting?

The Russian release changes the text/subtitles. The spoken dialogue remains in the game's original fictional language; there is no Russian voice-over.

## Verified file checksums

The tested image matched the NoRG `RUS-02706-B/C` reference:

```text
ISO MD5
942D99F722B6C6313B1B9630F9A2E50A
```

The extracted Russian `NICO.DAT`:

```text
Size:   2,667,340,678 bytes
SHA256: DA9325E95CE05F82D47DF76E6813FAC89F6B4096CAF5AE9E608517EE4EB3846E
```

The Russian and English files also had identical first 139,746 bytes. The replacement was tested in-game and Russian text appeared as expected. See [TEST-REPORT.md](TEST-REPORT.md) for the full technical notes.

## Compatibility

The method replaces a game data file in the Celosia NX assets folder, rather than relying on a console-specific feature. It should work the same way on other Switch models that run Celosia NX. The confirmed hands-on test was performed on a Switch V2 (Mariko).

---

<div align="center">

**Unofficial community guide · No game files included**

</div>
