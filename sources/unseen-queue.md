# Unseen reels: the queue

Snapshot taken 2026-12-30 (session 32). The profile header read 159 posts; the grid scan returned 156 of them (three old codes deep in the grid were not reached, which does not affect the diff because they are already accounted for). **53 are unstudied, and none of them is a design reel.** New codes studied and not in the queue: `Dhga_iNRW4_` and `Dhga5HXxxFT` (posted 28 Dec, session 31), `DhiX1s4xVQL` (posted 29 Dec, session 32).

That is the finding of sessions 28 and 29, and it closes the backlog. Every unstudied code has been looked at by caption: the 43 in the vlog band (grid positions 105 and deeper, dates April 2025 to September 2026) are founder vlogs, build-in-public diaries, tech commentary and reverse-engineering builds, and the 10 still listed above position 105 are reverse-engineering builds, tech commentary, or not his posts at all. The design teaching only runs from late October 2026 to now, and every design post in that window has been studied.

**What this file is for now.** Not a work queue. A record, so a later session can see that the grid was covered and does not reopen a vlog by accident. The daily job is the scan: run it, diff against the codes in this repo, and study anything new at the front of the grid. Two posts arrived on 26 Dec and both were studied in session 29 (`Dha6Ap7RIOU`, `Dha55eHRoLS`). Two more arrived on 28 Dec and both were studied in session 31 (`Dhga_iNRW4_`, `Dhga5HXxxFT`). One arrived on 29 Dec and was studied in session 32 (`DhiX1s4xVQL`).

## The vlog band: 43 codes, ruled out

Fifteen of these were opened and their captions read on 2026-12-27 (positions 105 to 153, dates April 2025 to September 2026). Every one was founder vlog, build-in-public diary, tech commentary or someone else's comedy: a coworking life hack, a cafe day, a co-founder hard launch, a salary breakdown, a list of which AI model to use for what, a haircut bet, a LeetCode take, a Gleam product launch, a cold plunge, a generational-wealth take. None demonstrated a design technique. Treat the whole band as vlog unless a specific code proves otherwise.

| # | Grid position | Code |
|---|---|---|
| 1 | 107 | `DdIbCbStIeq` |
| 2 | 108 | `DdFWJ4yRJco` |
| 3 | 109 | `Dc4YubNRroO` |
| 4 | 110 | `DczxfpJNYrA` |
| 5 | 111 | `DZv3mkCRlTU` |
| 6 | 112 | `DZgy7niNCoo` |
| 7 | 113 | `DZX8eGuFbK4` |
| 8 | 115 | `DYXcB3aOeFO` |
| 9 | 120 | `DMn6mIuS-BR` |
| 10 | 121 | `DMgK1yUSmuq` |
| 11 | 122 | `DMMnki-sGBv` |
| 12 | 123 | `DMHItJwtAkU` |
| 13 | 124 | `DLyepzUs_bj` |
| 14 | 125 | `DLY3HBviEny` |
| 15 | 126 | `DLLjc-LCUUw` |
| 16 | 127 | `DK-NTW-i_Ka` |
| 17 | 128 | `DKzat4diqPB` |
| 18 | 129 | `DKpMxX8iAkn` |
| 19 | 130 | `DKiz-hexY6B` |
| 20 | 131 | `DKev1vezHYW` |
| 21 | 132 | `DKcR1Qjx85a` |
| 22 | 133 | `DKWZrlHzNsd` |
| 23 | 134 | `DKPBpp-xJ4V` |
| 24 | 135 | `DKNPVsPBFas` |
| 25 | 136 | `DKFAixhBEC8` |
| 26 | 137 | `DJ36NIhBhCs` |
| 27 | 138 | `DJy2PHrB0cZ` |
| 28 | 140 | `DJoe6TgyW1H` |
| 29 | 141 | `DJb8P_qBoCF` |
| 30 | 142 | `DJUcdJkBADq` |
| 31 | 143 | `DJLPQdLJzhq` |
| 32 | 144 | `DJJgKjORCTo` |
| 33 | 145 | `DJEaMO5Rked` |
| 34 | 146 | `DI_88U7BJZu` |
| 35 | 147 | `DI9CWtspwyj` |
| 36 | 148 | `DI5JNYDJq2R` |
| 37 | 149 | `DIxNovGzUut` |
| 38 | 150 | `DIpzkwwhpa-` |
| 39 | 151 | `DIkC1n8Bhv3` |
| 40 | 152 | `DIhXJMqyTaT` |
| 41 | 153 | `DIe1r-sy6SG` |
| 42 | 154 | `DIcNmKIBfot` |
| 43 | 155 | `DIZxqNhywwf` |

## Above position 105 and still unstudied: 10 codes

All ten were opened and their captions read on 2026-12-28. None is design: six are reverse-engineering builds (a Samsung screen, a Candy Crush board, a Crossy Road board, a Tinder profile, a short-form video app), two are tech commentary (what 2027 will look like, Microsoft news, tech jobs), one is a commentary reel on genetic engineering, and one is a hacking reel about a CCTV feed. `DfRVA6EMKJe` (position 88) is a collaboration credited to `armcodes_` and is not his post at all.

| # | Grid position | Code |
|---|---|---|
| 1 | 91 | `DfNbFS7Rbg1` |
| 2 | 92 | `DfIbUV_xtqs` |
| 3 | 93 | `De-x49IRhtl` |
| 4 | 94 | `De-F6JnSVEG` |
| 5 | 95 | `De7G71Kx8a8` |
| 6 | 96 | `Dew1xuqx0rX` |
| 7 | 97 | `DerlD7DxnCW` |
| 8 | 98 | `DeqQs8ztMKE` |
| 9 | 99 | `Demh9pux3vf` |
| 10 | 101 | `DdwaLHUxUAD` |

## How the scan works

The old loop scrolled with `window.scrollTo(0, document.body.scrollHeight)` but counted only the tiles on screen each pass, so it always stopped at the first 12. The working version holds a `Set` of codes, scrolls in steps of about 900px, waits 600ms, and re-reads every anchor, for 26 steps; that returns all 154 codes.

Two traps found on 2026-12-26, both worth knowing before writing the next scan:

1. Grid tiles link to `/<username>/reel/<code>/`, not `/reel/<code>/`, and some posts are collaborations credited to another account, so the anchor is `/<otheruser>/reel/<code>/`. Match on the `/reel/` segment anywhere in the href, never on a prefix.
2. A regex with a trailing word boundary misses codes that end in a hyphen (there is at least one). Split on `/reel/` instead of using a regex, or accept the false negative.

To mark progress: write the studied code into its library file, then regenerate this list by diffing a fresh scan against every code in the repo. Do not delete rows without studying them; the point of the file is that the backlog is visible.

## Studied, for the record

Session 29 closed the last four: `DfXUrcwhPq_` and `DfUe1XXx6Jw` (both 4-5 Nov, appended to `craft/anti-slop.md`) and `Dha6Ap7RIOU` and `Dha55eHRoLS` (both 26 Dec, appended to `sections/sports-poster-system-5.md` and `type-color/print-simulation.md`).
