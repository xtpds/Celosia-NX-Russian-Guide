# Test Report

This document separates observed results from assumptions. It records one successful hardware test; it is not a claim of universal compatibility.

## Outcome

**Status: PASS — Russian in-game text confirmed.**

A Russian-translated `NICO.DAT` was copied over the English `NICO.DAT` used by Celosia NX. The game launched and displayed Russian text/subtitles on the tested Nintendo Switch.

## Test environment

| Field | Observed value |
|---|---|
| Game | _Shadow of the Colossus_ |
| Celosia NX game region | NTSC-U |
| Game serial expected by the port | `SCUS-97472` |
| Translation release label | NoRG `RUS-02706-B/C` |
| Console | Nintendo Switch V2 (Mariko) |
| Custom firmware | UltraNX |
| Target asset | `switch/celosia_nx/assets/NICO.DAT` |

The exact Celosia NX build identifier was not recorded in the test notes.

## File integrity observations

### Source ISO

Filename used during the test:

`Shadow of the Colossus [RUS NTSC].ISO`

- Size: `2,672,984,064` bytes
- MD5: `942D99F722B6C6313B1B9630F9A2E50A`
- The MD5 was checked against the NoRG `RUS-02706-B/C` reference and matched.

### Extracted translated asset

- Filename: `NICO.DAT`
- Size: `2,667,340,678` bytes
- SHA-256:

```text
DA9325E95CE05F82D47DF76E6813FAC89F6B4096CAF5AE9E608517EE4EB3846E
```

### English asset

- Size: `2,667,340,678` bytes
- SHA-256:

```text
5C16A61CE66E351DACD2FBB6952492D42D8C6C4BE6103E2FB743F234F986C4B0
```

### Header comparison

The first **139,746 bytes** of the English and translated `NICO.DAT` files were compared. They were identical byte-for-byte.

This supports the observation that the inspected header/table region has the same layout in both files. It does not, by itself, prove that every internal resource or offset is compatible.

## Extraction note

Windows did not mount the ISO through its normal mount action. 7-Zip listed the ISO contents and extracted `NICO.DAT`; it displayed a `Headers Error` during extraction, but the resulting file had the expected size and its hash was recorded. The resulting asset was then copied to the Switch and tested in-game successfully.

For independent reproduction, verify the extracted file's hash rather than relying only on the extraction tool's completion message.

## What was actually verified

- [x] The ISO MD5 matched the recorded NoRG reference checksum.
- [x] The translated `NICO.DAT` was extracted.
- [x] The extracted file's size and SHA-256 were recorded.
- [x] The first 139,746 bytes matched the English asset.
- [x] The translated file replaced the Celosia NX asset on the SD card.
- [x] Celosia NX launched and Russian text was visible in-game.

## Not verified

- [ ] Directly supplying the Russian ISO to the Celosia NX installer.
- [ ] A dedicated Russian `LANG.PAK` workflow.
- [ ] Other Switch hardware revisions.
- [ ] Other custom firmware distributions.
- [ ] Every Celosia NX build or future update.
- [ ] Every NoRG translation revision or a translation from another release group.
- [ ] Russian voice acting.

## Technical distinction: NICO.DAT vs LANG.PAK

The successful test documented here used a direct replacement of `NICO.DAT`.

Celosia NX also has a language-pack mechanism for certain language assets. That mechanism should not be confused with this test: no Russian `LANG.PAK` was built or tested as part of the confirmed procedure.

## Reproduction checklist

1. Record the exact Celosia NX build and console configuration.
2. Keep an untouched backup of the original asset.
3. Verify the source image and extracted `NICO.DAT` checksums.
4. Replace only the target `NICO.DAT`.
5. Launch the game and confirm that Russian text appears.
6. If it fails, restore the original asset and record the error without distributing copyrighted files.

---

*This report contains technical observations and checksums only. It does not include or reproduce the ISO or game data.*
