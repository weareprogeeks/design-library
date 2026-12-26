# Unseen reels: the queue

Snapshot taken 2026-12-27 (session 28). The profile header read 154 posts and a full grid scan returned all 154 codes in grid order; 57 are not yet studied, listed below with their position in the grid (1 = newest).

Working through it: the unseen are mostly the older half, scattered from position 40 down. Two ways to use it: take from the top (closer to recent, likelier to be the teaching series), or open a block per session and skip the ads on sight. A code is `instagram.com/reel/<code>/`.

This list is a snapshot. Re-scan before trusting it; new posts land at the front. When a code is studied, it is written up in a library file and its code appears there, which is how the next re-scan knows to drop it from this list.

| # | Grid position | Code |
|---|---|---|
| 1 | 81 | `DfXUrcwhPq_` |
| 2 | 84 | `DfUe1XXx6Jw` |
| 3 | 85 | `DfUd3XRxaDQ` |
| 4 | 88 | `DfRVA6EMKJe` |
| 5 | 89 | `DfNbFS7Rbg1` |
| 6 | 90 | `DfIbUV_xtqs` |
| 7 | 91 | `De-x49IRhtl` |
| 8 | 92 | `De-F6JnSVEG` |
| 9 | 93 | `De7G71Kx8a8` |
| 10 | 94 | `Dew1xuqx0rX` |
| 11 | 95 | `DerlD7DxnCW` |
| 12 | 96 | `DeqQs8ztMKE` |
| 13 | 97 | `Demh9pux3vf` |
| 14 | 99 | `DdwaLHUxUAD` |
| 15 | 105 | `DdIbCbStIeq` |
| 16 | 106 | `DdFWJ4yRJco` |
| 17 | 107 | `Dc4YubNRroO` |
| 18 | 108 | `DczxfpJNYrA` |
| 19 | 109 | `DZv3mkCRlTU` |
| 20 | 110 | `DZgy7niNCoo` |
| 21 | 111 | `DZX8eGuFbK4` |
| 22 | 113 | `DYXcB3aOeFO` |
| 23 | 118 | `DMn6mIuS-BR` |
| 24 | 119 | `DMgK1yUSmuq` |
| 25 | 120 | `DMMnki-sGBv` |
| 26 | 121 | `DMHItJwtAkU` |
| 27 | 122 | `DLyepzUs_bj` |
| 28 | 123 | `DLY3HBviEny` |
| 29 | 124 | `DLLjc-LCUUw` |
| 30 | 125 | `DK-NTW-i_Ka` |
| 31 | 126 | `DKzat4diqPB` |
| 32 | 127 | `DKpMxX8iAkn` |
| 33 | 128 | `DKiz-hexY6B` |
| 34 | 129 | `DKev1vezHYW` |
| 35 | 130 | `DKcR1Qjx85a` |
| 36 | 131 | `DKWZrlHzNsd` |
| 37 | 132 | `DKPBpp-xJ4V` |
| 38 | 133 | `DKNPVsPBFas` |
| 39 | 134 | `DKFAixhBEC8` |
| 40 | 135 | `DJ36NIhBhCs` |
| 41 | 136 | `DJy2PHrB0cZ` |
| 42 | 138 | `DJoe6TgyW1H` |
| 43 | 139 | `DJb8P_qBoCF` |
| 44 | 140 | `DJUcdJkBADq` |
| 45 | 141 | `DJLPQdLJzhq` |
| 46 | 142 | `DJJgKjORCTo` |
| 47 | 143 | `DJEaMO5Rked` |
| 48 | 144 | `DI_88U7BJZu` |
| 49 | 145 | `DI9CWtspwyj` |
| 50 | 146 | `DI5JNYDJq2R` |
| 51 | 147 | `DIxNovGzUut` |
| 52 | 148 | `DIpzkwwhpa-` |
| 53 | 149 | `DIkC1n8Bhv3` |
| 54 | 150 | `DIhXJMqyTaT` |
| 55 | 151 | `DIe1r-sy6SG` |
| 56 | 152 | `DIcNmKIBfot` |
| 57 | 153 | `DIZxqNhywwf` |

## How the scan works

The old loop scrolled with `window.scrollTo(0, document.body.scrollHeight)` but counted only the tiles on screen each pass, so it always stopped at the first 12. The working version holds a `Set` of codes, scrolls in steps of about 900px, waits 600ms, and re-reads every anchor, for 26 steps; that returns all 154 codes.

Two traps found on 2026-12-26, both worth knowing before writing the next scan:

1. Grid tiles link to `/<username>/reel/<code>/`, not `/reel/<code>/`, and some posts are collaborations credited to another account, so the anchor is `/<otheruser>/reel/<code>/`. Match on the `/reel/` segment anywhere in the href, never on a prefix.
2. A regex with a trailing word boundary misses codes that end in a hyphen (there is at least one). Split on `/reel/` instead of using a regex, or accept the false negative.

To mark progress: write the studied code into its library file, then regenerate this list by diffing a fresh scan against every code in the repo. Do not delete rows without studying them; the point of the file is that the backlog is visible.

## Triage notes

Codes looked at by caption only (no frames pass), kept in the table above so a later session can decide them:

- `DfXUrcwhPq_` (position 81, 28s, 696 likes, 5 comments). Short and lightly engaged; unopened.
- `DfUe1XXx6Jw` (position 84, 26s, 11K likes, 711 comments). Caption asks whether to release an unslop skill. Likely another unslop teaching episode; content probably belongs in `craft/anti-slop.md`.
- `DfUd3XRxaDQ` (position 85, 72s, 27K likes). Tagged `#reverseengineering`, caption "Hopefully IG doesnt take this down". Probably not design; unopened.
- `DfRVA6EMKJe` (position 88, 20s, 53K likes). A collaboration credited to `armcodes_`; not his post, so it is not part of this study. Skip it unless the format itself turns out to be his.
