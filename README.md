# png-squeeze-01-run-20261127

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/Anggit98tkj/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/Anggit98tkj/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

A lossless PNG squeezer for screenshots. One program answers all 8 instances of a set in a single run: it decodes each 1280x720 RGBA screenshot and writes it again as a PNG in as few bytes as it can, every pixel exact, including fully transparent pixels' colours.

Bounty: [png-squeeze-01-run-20261127](https://make.fun/bounty/png-squeeze-01-run-20261127) - "Squeeze screenshots into the smallest PNG, 27 November 2026", $100, harness program/v1. Competition opened 2026-11-27T05:00:00Z and closes 29 Nov 2026 12:00 WIB.

## Method

For each screenshot the program analyses the pixels (opaque? grey? at most 256 colours? a single transparent key?) and tries every colour form the image can hold exactly: palette by count and by luminance, grey / grey+alpha / RGB / RGBA, with a tRNS key where one applies. For each form it tries the filter choices: fixed filters 0/1/2/4, per-row minimum-sum, fewest-distinct-pairs, and per-row brute force (each row's filter chosen by its deflate at level 4 after the 32 KiB written before it). Each candidate is screened by zlib level 6. The two best are re-weighed at zlib level 9 (default, filtered, and memLevel 8) and the smallest stream overall wins: level 6 sometimes beats level 9 on this data.

Pure Node built-ins, nothing installed, no network, no clock, no randomness: two runs write byte-identical output, verified with sha256 over all 8 answers. One run over the practice set takes about 17 to 21 seconds, inside the 60 second wall.

## Practice result

On the kit's practice set the entry scores **705,347** of 1,000,000 (house baseline fixed-paeth 1.0.0 scores 420,399; the scale compressor's own size would score 666,667). All 8 instances answered, every pixel exact.

| instance | theme | bytes | scale | points |
| --- | --- | --- | --- | --- |
| i001 | flat | 12,496 | 13,547 | 718.4 |
| i002 | rich | 51,852 | 55,063 | 705.5 |
| i003 | alpha | 106,644 | 107,892 | 674.4 |
| i004 | grey | 105,605 | 110,521 | 696.3 |
| i005 | flat | 16,552 | 18,669 | 742.3 |
| i006 | rich | 178,840 | 185,295 | 689.9 |
| i007 | alpha | 60,890 | 64,285 | 701.9 |
| i008 | grey | 24,897 | 26,807 | 714.2 |

## Files

- `main.ts` - Node 22 entry point. Reads `/input/<id>/image.png` (or `$MAKEFUN_INPUT_DIR`) and writes `/output/<id>/image.png` (or `$MAKEFUN_OUTPUT_DIR`), creating each output directory itself.
- `LICENSE` - MIT.

## Run it

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```
