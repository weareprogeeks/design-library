# Unseen reels: the queue

Snapshot taken 2026-12-26 (session 27). The profile header read 154 posts and a full grid scan returned all 154 codes in grid order; 60 are not yet studied, listed below with their position in the grid (1 = newest).

Working through it: the unseen are mostly the older half, scattered from position 40 down. Two ways to use it: take from the top (closer to recent, likelier to be the teaching series), or open a block per session and skip the ads on sight. A code is `instagram.com/reel/<code>/`.

This list is a snapshot. Re-scan before trusting it; new posts land at the front. When a code is studied, it is written up in a library file and its code appears there, which is how the next re-scan knows to drop it from this list.

| # | Grid position | Code |
|---|---|---|
| 1 | 3 | `DhV7viax4K1` |
| 2 | 79 | `DfcnAJFhAa1` |
| 3 | 81 | `DfXUrcwhPq_` |
| 4 | 83 | `DfSbrNrR3Gu` |
| 5 | 84 | `DfUe1XXx6Jw` |
| 6 | 85 | `DfUd3XRxaDQ` |
| 7 | 88 | `DfRVA6EMKJe` |
| 8 | 89 | `DfNbFS7Rbg1` |
| 9 | 90 | `DfIbUV_xtqs` |
| 10 | 91 | `De-x49IRhtl` |
| 11 | 92 | `De-F6JnSVEG` |
| 12 | 93 | `De7G71Kx8a8` |
| 13 | 94 | `Dew1xuqx0rX` |
| 14 | 95 | `DerlD7DxnCW` |
| 15 | 96 | `DeqQs8ztMKE` |
| 16 | 97 | `Demh9pux3vf` |
| 17 | 99 | `DdwaLHUxUAD` |
| 18 | 105 | `DdIbCbStIeq` |
| 19 | 106 | `DdFWJ4yRJco` |
| 20 | 107 | `Dc4YubNRroO` |
| 21 | 108 | `DczxfpJNYrA` |
| 22 | 109 | `DZv3mkCRlTU` |
| 23 | 110 | `DZgy7niNCoo` |
| 24 | 111 | `DZX8eGuFbK4` |
| 25 | 113 | `DYXcB3aOeFO` |
| 26 | 118 | `DMn6mIuS-BR` |
| 27 | 119 | `DMgK1yUSmuq` |
| 28 | 120 | `DMMnki-sGBv` |
| 29 | 121 | `DMHItJwtAkU` |
| 30 | 122 | `DLyepzUs_bj` |
| 31 | 123 | `DLY3HBviEny` |
| 32 | 124 | `DLLjc-LCUUw` |
| 33 | 125 | `DK-NTW-i_Ka` |
| 34 | 126 | `DKzat4diqPB` |
| 35 | 127 | `DKpMxX8iAkn` |
| 36 | 128 | `DKiz-hexY6B` |
| 37 | 129 | `DKev1vezHYW` |
| 38 | 130 | `DKcR1Qjx85a` |
| 39 | 131 | `DKWZrlHzNsd` |
| 40 | 132 | `DKPBpp-xJ4V` |
| 41 | 133 | `DKNPVsPBFas` |
| 42 | 134 | `DKFAixhBEC8` |
| 43 | 135 | `DJ36NIhBhCs` |
| 44 | 136 | `DJy2PHrB0cZ` |
| 45 | 138 | `DJoe6TgyW1H` |
| 46 | 139 | `DJb8P_qBoCF` |
| 47 | 140 | `DJUcdJkBADq` |
| 48 | 141 | `DJLPQdLJzhq` |
| 49 | 142 | `DJJgKjORCTo` |
| 50 | 143 | `DJEaMO5Rked` |
| 51 | 144 | `DI_88U7BJZu` |
| 52 | 145 | `DI9CWtspwyj` |
| 53 | 146 | `DI5JNYDJq2R` |
| 54 | 147 | `DIxNovGzUut` |
| 55 | 148 | `DIpzkwwhpa-` |
| 56 | 149 | `DIkC1n8Bhv3` |
| 57 | 150 | `DIhXJMqyTaT` |
| 58 | 151 | `DIe1r-sy6SG` |
| 59 | 152 | `DIcNmKIBfot` |
| 60 | 153 | `DIZxqNhywwf` |

Note on the top row: position 3 (`DhV7viax4K1`) is a paid ad for base44.app, not design teaching. Skip it unless the ad itself is the thing wanted.

## How the scan works

The old loop scrolled with `window.scrollTo(0, document.body.scrollHeight)` but counted only the tiles on screen each pass, so it always stopped at the first 12. The working version holds a `Set` of codes, scrolls in steps of about 900px, waits 600ms, and re-reads every anchor, for 26 steps; that returns all 154 codes.

Two traps found on 2026-12-26, both worth knowing before writing the next scan:

1. Grid tiles link to `/<username>/reel/<code>/`, not `/reel/<code>/`, and some posts are collaborations credited to another account, so the anchor is `/<otheruser>/reel/<code>/`. Match on the `/reel/` segment anywhere in the href, never on a prefix.
2. A regex with a trailing word boundary misses codes that end in a hyphen (there is at least one). Split on `/reel/` instead of using a regex, or accept the false negative.

To mark progress: write the studied code into its library file, then regenerate this list by diffing a fresh scan against every code in the repo. Do not delete rows without studying them; the point of the file is that the backlog is visible.
