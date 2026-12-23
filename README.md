<div align="center">

# Celosia NX — Russian Language Guide

**A community-tested guide to using the Russian text translation with the Celosia NX port of _Shadow of the Colossus_ on Nintendo Switch.**

[Русская версия](README.ru.md) · [Test report](TEST-REPORT.md) · [Disclaimer](DISCLAIMER.md)

</div>

---

## What this project does

This repository documents a method that was **successfully tested on real Nintendo Switch hardware**: replacing the game's existing `NICO.DAT` asset in a Celosia NX installation with the corresponding file from a Russian-translated NTSC-U game image.

The result of the test was a working Celosia NX game with Russian in-game text/subtitles.

This is a documentation and compatibility project. **It does not host the game, the translated game data, an ISO, or a binary patch.**

## At a glance

| Item | Tested configuration |
|---|---|
| Game | _Shadow of the Colossus_ |
| Celosia NX input region | NTSC-U |
| Game serial | `SCUS-97472` |
| Translation source edition | NoRG `RUS-02706-B/C` |
| Console | Nintendo Switch V2 (Mariko) |
| Custom firmware | UltraNX |
| File replaced | `switch/celosia_nx/assets/NICO.DAT` |
| Result | **Russian text confirmed in-game** |

Only the configuration above has been confirmed. Other console revisions, Celosia NX builds, and translation releases may behave differently.

## Installation

> **You need your own legally obtained game files and your own copy of the Russian-translated game data.** This guide does not provide either.

1. Install and launch Celosia NX normally at least once, so its game asset folder exists on your SD card.
2. On the SD card, open:
   `switch/celosia_nx/assets/`
3. Make a backup of the existing `NICO.DAT`. For example, rename it to:
   `NICO.DAT.english-backup`
4. Obtain the Russian `NICO.DAT` from your own Russian-translated game image using a suitable extraction tool on your computer.
5. Copy that file into the same folder and make sure its final name is exactly:
   `NICO.DAT`
6. Safely eject the SD card, put it back in the Switch, and launch Celosia NX.

### Restore the original language

Delete or move the replacement `NICO.DAT`, then rename your backup back to `NICO.DAT`. Keep the backup until you have confirmed that the game works.

### Important notes

- Do not copy the ISO itself to the Celosia NX assets folder.
- Do not rename the translated file to `LANG.PAK`. The tested method is a direct `NICO.DAT` replacement.
- Do not delete the original file before making a backup.
- If the game fails to start, restore the original `NICO.DAT` first. Check that the replacement is complete and named exactly as shown.

## Verification

The test image's MD5 matched the NoRG `RUS-02706-B/C` reference checksum:

```text
ISO MD5
942D99F722B6C6313B1B9630F9A2E50A
```

The extracted translated `NICO.DAT` had this SHA-256:

```text
DA9325E95CE05F82D47DF76E6813FAC89F6B4096CAF5AE9E608517EE4EB3846E
```

The translated and English `NICO.DAT` files had identical first 139,746 bytes, including the inspected header region. The replacement was then tested in-game and Russian text was confirmed. More details and limitations are in [TEST-REPORT.md](TEST-REPORT.md).

## FAQ

**Is this a Russian voice-over?**  
No. The confirmed result is Russian text/subtitles. No Russian voice acting is claimed.

**Does this add Russian as a selectable language in Celosia NX?**  
No. The tested procedure replaces the game's `NICO.DAT` asset. It is not a language-selection feature.

**Can I feed the Russian ISO directly into the Celosia NX installer?**  
That has not been tested. This guide only documents the confirmed manual file-replacement method.

**Does it work on every Switch and every Celosia NX release?**  
Not established. The exact tested setup is listed above.

**Where can I download the translated file?**  
This repository does not distribute it. Obtain translation files through sources and channels authorised by their respective creators.

## Project scope

This repository aims to provide clear, reproducible documentation while respecting the work of the Celosia NX developers, the original game's rights holders, and the translation creators. It intentionally contains no proprietary game assets.

See [DISCLAIMER.md](DISCLAIMER.md) before redistributing or modifying anything related to the translation.

---

<div align="center">

**Unofficial community documentation · No game files included**

</div>
