# Technical Test Report

## Result

**PASS — Russian text/subtitles work in Celosia NX.**

The English `NICO.DAT` in the Celosia NX assets folder was replaced with the Russian file extracted from the NoRG `RUS-02706-B/C` NTSC release. Celosia NX launched and Russian text appeared in-game.

## Test setup

| Item | Value |
|---|---|
| Game | _Shadow of the Colossus_ |
| Region | NTSC-U |
| Game serial | `SCUS-97472` |
| Russian release | NoRG `RUS-02706-B/C` |
| Console | Nintendo Switch V2 (Mariko) |
| Custom firmware | UltraNX |
| Replaced file | `switch/celosia_nx/assets/NICO.DAT` |

## File verification

### ISO image

- Filename: `Shadow of the Colossus [RUS NTSC].ISO`
- Size: `2,672,984,064` bytes
- MD5: `942D99F722B6C6313B1B9630F9A2E50A`
- The MD5 matched the NoRG `RUS-02706-B/C` reference checksum.

### Russian NICO.DAT

- Size: `2,667,340,678` bytes
- SHA-256:

```text
DA9325E95CE05F82D47DF76E6813FAC89F6B4096CAF5AE9E608517EE4EB3846E
```

### Original English NICO.DAT

- Size: `2,667,340,678` bytes
- SHA-256:

```text
5C16A61CE66E351DACD2FBB6952492D42D8C6C4BE6103E2FB743F234F986C4B0
```

### Header comparison

The first **139,746 bytes** of the English and Russian files were identical byte-for-byte. This confirms that the inspected header/table region has the same byte layout in both files.

## Extraction note

Windows did not mount the ISO through its normal mount action. 7-Zip listed the ISO contents and extracted `NICO.DAT`. It displayed a `Headers Error` during extraction, but the resulting file had the expected size, its hash was recorded, and the file worked after being copied to the Switch.

For anyone reproducing the process, checking the extracted file's SHA-256 is a useful way to confirm that the file matches the tested one.

## Compatibility notes

The replacement is made in Celosia NX's game asset folder. It does not depend on a Mariko-specific feature, so the same procedure should apply to other Switch models that support Celosia NX.

The hands-on test recorded in this report was performed on a Switch V2 (Mariko) with UltraNX.

## Initial installer route

It may also be possible to select the Russian NTSC image during the initial Celosia NX installation and let the installer extract the game data itself. This is a reasonable route to try, but it has not been tested yet. The manual `NICO.DAT` replacement is the method confirmed here.

## Language details

The Russian release provides Russian text/subtitles. The game's spoken dialogue remains in its original fictional language; this is not a Russian voice-over.

## Confirmed checklist

- [x] ISO MD5 matches the recorded NoRG reference.
- [x] Russian `NICO.DAT` extracted and its size/SHA-256 recorded.
- [x] First 139,746 bytes match the English file.
- [x] Russian file copied into the Celosia NX assets folder.
- [x] Celosia NX launched successfully.
- [x] Russian text/subtitles visible in-game.

---

*This report records the tested result and checksums. No ISO or game assets are included in this repository.*
