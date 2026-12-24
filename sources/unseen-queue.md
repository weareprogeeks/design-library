# Unseen reels: the queue

Snapshot taken 2026-12-25 (session 26). The profile header read 151 posts. A full grid scan returned all 151 codes in grid order; 65 of them are not yet studied, and this is that list with each code's position in the grid (1 = newest).

Working through it: newest first is not possible from this list alone, because the unseen ones are older posts scattered from position 41 down. Two ways to use it: pick from the top (closest to recent, likelier to be the design-teaching series we want), or open a block per session and skip the ads on sight. A code is `instagram.com/reel/<code>/`.

This list is a snapshot. Re-scan before trusting it; new posts land at the front and the ones studied since are marked off in `sources/LOG.md`.

| # | Grid position | Code |
|---|---|---|
| 1 | 41 | `DgIYTG0xNrM` |
| 2 | 51 | `Df7mglXhp1e` |
| 3 | 66 | `DfsUJ5Wx4TO` |
| 4 | 69 | `Dfh2rl0Byym` |
| 5 | 74 | `DffEWqKhKWo` |
| 6 | 75 | `DfcssAvBG7L` |
| 7 | 76 | `DfcnAJFhAa1` |
| 8 | 78 | `DfXUrcwhPq_` |
| 9 | 80 | `DfSbrNrR3Gu` |
| 10 | 81 | `DfUe1XXx6Jw` |
| 11 | 82 | `DfUd3XRxaDQ` |
| 12 | 85 | `DfRVA6EMKJe` |
| 13 | 86 | `DfNbFS7Rbg1` |
| 14 | 87 | `DfIbUV_xtqs` |
| 15 | 88 | `De-x49IRhtl` |
| 16 | 89 | `De-F6JnSVEG` |
| 17 | 90 | `De7G71Kx8a8` |
| 18 | 91 | `Dew1xuqx0rX` |
| 19 | 92 | `DerlD7DxnCW` |
| 20 | 93 | `DeqQs8ztMKE` |
| 21 | 94 | `Demh9pux3vf` |
| 22 | 96 | `DdwaLHUxUAD` |
| 23 | 102 | `DdIbCbStIeq` |
| 24 | 103 | `DdFWJ4yRJco` |
| 25 | 104 | `Dc4YubNRroO` |
| 26 | 105 | `DczxfpJNYrA` |
| 27 | 106 | `DZv3mkCRlTU` |
| 28 | 107 | `DZgy7niNCoo` |
| 29 | 108 | `DZX8eGuFbK4` |
| 30 | 110 | `DYXcB3aOeFO` |
| 31 | 115 | `DMn6mIuS-BR` |
| 32 | 116 | `DMgK1yUSmuq` |
| 33 | 117 | `DMMnki-sGBv` |
| 34 | 118 | `DMHItJwtAkU` |
| 35 | 119 | `DLyepzUs_bj` |
| 36 | 120 | `DLY3HBviEny` |
| 37 | 121 | `DLLjc-LCUUw` |
| 38 | 122 | `DK-NTW-i_Ka` |
| 39 | 123 | `DKzat4diqPB` |
| 40 | 124 | `DKpMxX8iAkn` |
| 41 | 125 | `DKiz-hexY6B` |
| 42 | 126 | `DKev1vezHYW` |
| 43 | 127 | `DKcR1Qjx85a` |
| 44 | 128 | `DKWZrlHzNsd` |
| 45 | 129 | `DKPBpp-xJ4V` |
| 46 | 130 | `DKNPVsPBFas` |
| 47 | 131 | `DKFAixhBEC8` |
| 48 | 132 | `DJ36NIhBhCs` |
| 49 | 133 | `DJy2PHrB0cZ` |
| 50 | 135 | `DJoe6TgyW1H` |
| 51 | 136 | `DJb8P_qBoCF` |
| 52 | 137 | `DJUcdJkBADq` |
| 53 | 138 | `DJLPQdLJzhq` |
| 54 | 139 | `DJJgKjORCTo` |
| 55 | 140 | `DJEaMO5Rked` |
| 56 | 141 | `DI_88U7BJZu` |
| 57 | 142 | `DI9CWtspwyj` |
| 58 | 143 | `DI5JNYDJq2R` |
| 59 | 144 | `DIxNovGzUut` |
| 60 | 145 | `DIpzkwwhpa-` |
| 61 | 146 | `DIkC1n8Bhv3` |
| 62 | 147 | `DIhXJMqyTaT` |
| 63 | 148 | `DIe1r-sy6SG` |
| 64 | 149 | `DIcNmKIBfot` |
| 65 | 150 | `DIZxqNhywwf` |

## How the scan works (the fix that made it possible)

The old loop scrolled with `window.scrollTo(0, document.body.scrollHeight)` and waited, but it counted the tiles on screen each pass instead of accumulating them, so it always stopped at the first 12 and never advanced. The fix: hold a `Set` of codes across iterations, scroll to the bottom of the document, wait about 900ms, read the links again, and repeat up to 40 times. That returns all 151 codes in grid order. Saved as `/tmp/codes26.txt` during session 26.

To mark progress: add newly studied codes to the known list, re-diff, and rewrite this file. Do not delete rows without studying them; the point of the file is that the backlog is visible.
