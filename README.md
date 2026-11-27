# makefun-png-squeeze-01-run-20261127

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/algifarri/makefun-png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/algifarri/makefun-png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

**A lossless PNG re-encoder for 1280x720 RGBA screenshots.** One program,
`main.ts`, answers a whole set of 8 instances in one run (Node 22, built-ins
only, no dependencies): it decodes each stored/unfiltered input PNG, then
writes the same pixels back in as few bytes as it can.

How it squeezes:

- **Cheapest exact representation per image** — palette (at most 256 colours,
  tried in count order and in luminance order, transparent entries first),
  grey / grey+alpha, RGB / RGBA, or a single transparent colour keyed by a
  `tRNS` chunk instead of an alpha channel. Fully-transparent pixels keep
  their colour exactly.
- **Per-row filter search** — every row is tried unfiltered and under the Sub,
  Up, Average and Paeth filters, chosen by the minimum-signed-sum heuristic,
  a fewest-distinct-byte-pairs heuristic, or per-row brute force weighed by a
  small zlib run over the preceding 32 KiB of filtered data.
- **Strong final deflate** — the winning form is weighed at zlib level 6,
  then re-deflated at level 9 under several memLevel/strategy settings and
  the smallest stream wins.

Every candidate is weighed by its actual zlib bytes, so the choice is fully
deterministic: no clock, no randomness, no environment input. If anything
unexpected happens on one instance, the entry falls back to copying that
instance's stored input PNG, so the instance stays answered.

Local run on the practice set (from the kit directory):

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```
