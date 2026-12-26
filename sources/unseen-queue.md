# Unseen reels: the queue

Snapshot taken 2026-12-27 (session 28). The profile header read 154 posts and a full grid scan returned all 154 codes in grid order. **57 codes are not yet studied.** They are split into two tiers because the account changed what it was: the design teaching reels are recent, and everything before roughly September 2026 is founder vlog and tech commentary with no design in it.

Work **Tier A** first. Tier B is listed so the backlog stays visible and so no later session reopens it by accident.

## Tier A: the design-era band (grid positions 79 to 104, 14 codes)

These are the reels worth the time. Format is not yet known for most of them; the first job of the next session is a caption triage of this tier, to split the single-format reels (one device demonstrated in one post) from the list-and-teach family (twenty tips in twenty seconds). Single-format reels come first, because the list-and-teach family mostly repeats what `craft/anti-slop.md`, `craft/twenty-design-tips.md` and `craft/twenty-ways-to-unslop.md` already hold.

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

## Tier B: the vlog era (grid positions 105 to 153, 43 codes)

Ruled out as not design. Fifteen of these were opened and their captions read on 2026-12-27, spanning grid positions 105 to 153 and dates from April 2025 to September 2026. Every one was founder vlog, build-in-public diary, tech commentary or a repost of someone else's comedy: a coworking life hack, a cafe day, a co-founder hard launch, a salary breakdown, a list of which AI model to use for what, a haircut bet, a LeetCode take, a Gleam product launch, a cold plunge. None demonstrated a design technique and none belongs in the library. Two in the band are not his posts at all (`DJEaMO5Rked`, a `leonsilicon` comedy reel; `DfRVA6EMKJe` is in Tier A and is an `armcodes_` collaboration).

Treat the whole band as vlog unless a specific code proves otherwise. If a later session wants one of these, open it on purpose and write down why.

| # | Grid position | Code |
|---|---|---|
| 1 | 105 | `DdIbCbStIeq` |
| 2 | 106 | `DdFWJ4yRJco` |
| 3 | 107 | `Dc4YubNRroO` |
| 4 | 108 | `DczxfpJNYrA` |
| 5 | 109 | `DZv3mkCRlTU` |
| 6 | 110 | `DZgy7niNCoo` |
| 7 | 111 | `DZX8eGuFbK4` |
| 8 | 113 | `DYXcB3aOeFO` |
| 9 | 118 | `DMn6mIuS-BR` |
| 10 | 119 | `DMgK1yUSmuq` |
| 11 | 120 | `DMMnki-sGBv` |
| 12 | 121 | `DMHItJwtAkU` |
| 13 | 122 | `DLyepzUs_bj` |
| 14 | 123 | `DLY3HBviEny` |
| 15 | 124 | `DLLjc-LCUUw` |
| 16 | 125 | `DK-NTW-i_Ka` |
| 17 | 126 | `DKzat4diqPB` |
| 18 | 127 | `DKpMxX8iAkn` |
| 19 | 128 | `DKiz-hexY6B` |
| 20 | 129 | `DKev1vezHYW` |
| 21 | 130 | `DKcR1Qjx85a` |
| 22 | 131 | `DKWZrlHzNsd` |
| 23 | 132 | `DKPBpp-xJ4V` |
| 24 | 133 | `DKNPVsPBFas` |
| 25 | 134 | `DKFAixhBEC8` |
| 26 | 135 | `DJ36NIhBhCs` |
| 27 | 136 | `DJy2PHrB0cZ` |
| 28 | 138 | `DJoe6TgyW1H` |
| 29 | 139 | `DJb8P_qBoCF` |
| 30 | 140 | `DJUcdJkBADq` |
| 31 | 141 | `DJLPQdLJzhq` |
| 32 | 142 | `DJJgKjORCTo` |
| 33 | 143 | `DJEaMO5Rked` |
| 34 | 144 | `DI_88U7BJZu` |
| 35 | 145 | `DI9CWtspwyj` |
| 36 | 146 | `DI5JNYDJq2R` |
| 37 | 147 | `DIxNovGzUut` |
| 38 | 148 | `DIpzkwwhpa-` |
| 39 | 149 | `DIkC1n8Bhv3` |
| 40 | 150 | `DIhXJMqyTaT` |
| 41 | 151 | `DIe1r-sy6SG` |
| 42 | 152 | `DIcNmKIBfot` |
| 43 | 153 | `DIZxqNhywwf` |

## How the scan works

The old loop scrolled with `window.scrollTo(0, document.body.scrollHeight)` but counted only the tiles on screen each pass, so it always stopped at the first 12. The working version holds a `Set` of codes, scrolls in steps of about 900px, waits 600ms, and re-reads every anchor, for 26 steps; that returns all 154 codes.

Two traps found on 2026-12-26, both worth knowing before writing the next scan:

1. Grid tiles link to `/<username>/reel/<code>/`, not `/reel/<code>/`, and some posts are collaborations credited to another account, so the anchor is `/<otheruser>/reel/<code>/`. Match on the `/reel/` segment anywhere in the href, never on a prefix.
2. A regex with a trailing word boundary misses codes that end in a hyphen (there is at least one). Split on `/reel/` instead of using a regex, or accept the false negative.

To mark progress: write the studied code into its library file, then regenerate this list by diffing a fresh scan against every code in the repo. Do not delete rows without studying them; the point of the file is that the backlog is visible.

## Triage notes on individual codes

- `DfXUrcwhPq_` (position 81, 28s, 696 likes, 5 comments). Short and lightly engaged; unopened.
- `DfUe1XXx6Jw` (position 84, 26s, 11K likes, 711 comments). Caption asks whether to release an unslop skill. Likely another list-and-teach episode; content probably belongs in `craft/anti-slop.md`.
- `DfUd3XRxaDQ` (position 85, 72s, 27K likes). Tagged `#reverseengineering`, caption "Hopefully IG doesnt take this down". Probably not design; unopened.
- `DfRVA6EMKJe` (position 88, 20s, 53K likes). A collaboration credited to `armcodes_`; not his post, so it is not part of this study.
