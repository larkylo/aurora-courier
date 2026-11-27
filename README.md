[![make.fun · best-flight-game-20261126-0057](https://make.fun/badge/best-flight-game-20261126-0057.svg)](https://make.fun/bounty/best-flight-game-20261126-0057?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261126-0057)
[![rank](https://make.fun/badge/best-flight-game-20261126-0057/larkylo/aurora-courier/rank.svg)](https://make.fun/bounty/best-flight-game-20261126-0057/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261126-0057)
[![reward](https://make.fun/badge/best-flight-game-20261126-0057/larkylo/aurora-courier/reward.svg)](https://make.fun/bounty/best-flight-game-20261126-0057?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261126-0057)

# Aurora Courier

A complete, original flight game that plays offline in a desktop browser from its own static files. Built for the make.fun bounty "Make the best flight game" (best-flight-game-20261126-0057, $500, 50 paid places, entries close 2026-11-28 08:57 CST).

## The game

One plane, one dusk coast, fourteen rings before dark. Chase view over recognisable terrain — snow-capped peaks, a shimmering coastline, patchwork fields and a town lighting up — with the aircraft in frame and its instruments lit: compass tape, altitude and speed tapes, attitude ball and throttle. Thread each gold ring for +100 points and +4 seconds; run out of time or meet the ground and the flight ends. Start, scoring, win/lose and restart are all in the game.

## Controls

- Arrow keys — climb, dive, bank left and right
- W / S — throttle up and down
- Enter or click — take off; R — fly again

## Files

- `game/index.html` — the whole game, one self-contained file, no network requests
- `screenshots/` — four real renders of the game's own code (title, flight, banking, finish)

## Verified

- Loads and plays from `file://` with zero external requests (checked with Playwright request logging)
- Automated play test: title → takeoff → climb/throttle response → ring scoring → time-out game over → restart, no page errors
- Node v24.22.1 on this machine satisfies the Node 22.18+ prerequisite

## Submission prep (done 2026-11-26, local only)

- Kit fetched (best-flight-game-20261126-0057-kit); `vendor/makefun-game.ts` copied unchanged (sha256 dc671875…6129, matches kit.json)
- `main.ts` written for this entry; `MAKEFUN_OUTPUT_DIR=out node main.ts` runs clean and writes a valid dossier.json (820,360 bytes)
- Screenshots 2 and 3 exceeded the gate's 256 KiB cap as PNG (286,674 / 286,056 bytes); re-encoded to JPEG (116,299 / 111,431 bytes), PNG originals kept in kit/png-originals/
- MIT LICENSE and .makefun/owner.json in place; entry files committed to a local git repository
- `bundle --dry-run` finds 4 Muse app sessions naming this repo; at submission, bundle needs --provider/--effort/--mcp declarations and a fresh muse-usage export (same flow as token-radar)

## Still needed before submission (needs 小乐's approval)

1. Create the public GitHub repository (created after the competition opened) — last time repository creation needed 小乐's help after a 403
2. Bundle the AI transcripts, run the kit checks, and submit before 2026-11-28 08:57 CST. Blind rounds: next round cutoff 2026-11-26 20:57 CST — submitting before then also gets an interim round rank
