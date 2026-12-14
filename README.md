# mistline-entry

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/aigaii/mistline-entry/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/aigaii/mistline-entry/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

**Mistline — First Light Fishing** — one dawn on a misty lake, a lantern on the dock, and four minutes of daylight to prove what the day was worth. Cast into glassy water where fish silhouettes drift under the surface, watch the bobber for nibbles, strike on the bite, then play the tension: hold to reel, ease off when the fish surges, keep the needle in the green — too much and the line snaps, too little and it shakes the hook. Every catch lands in the **catch log** with species, weight and coin value; spend coins in the **tackle shop** on rod, bait and line upgrades, and chase the **Dawn Leviathan** before the sun is fully up and the day is graded.

## Run it

Open `game/index.html` in a desktop browser. That's it — one self-contained file, zero dependencies, no network, works offline and from `file://`.

Watch it play itself: `game/index.html?demo=1&seed=7` (the autopilot casts, hooks and plays the tension through the real game logic; press any key or click to take over). `?seed=N` fixes the random seed, `?day=SECONDS` sets the day length.

## How to play

- **Cast:** move the mouse to aim, hold **SPACE** or the mouse button to charge power, release to cast. Farther water hides bigger, rarer fish.
- **Bite:** a fish circles the bobber and nibbles — steady… When it plunges and the **!** flashes, press **SPACE** / click fast to hook it. Pressing early reels in an empty hook.
- **Fight:** hold to reel (tension rises), release to give line (tension falls). Keep the needle in the **green PERFECT zone** to gain line fastest. Red zone fills the snap meter; slack lets it shake free. Fish **surge** without much warning — ease off or lose them.
- **Species:** 8 to discover, from Bluegill and Yellow Perch up through Golden Koi and Moonlit Sturgeon to the legendary Dawn Leviathan. Rarity, weight and coin value all show on the catch card and in the log.
- **Shop (B):** Rod (farther casts, faster reeling), Bait (rarer fish, quicker bites), Line (wider green zone, tougher line) — 3 levels each, bought with coins between casts, keys **1/2/3** or click.
- **Log (L):** every catch counted with species, kilograms and worth, species discovered x/8, best catch, and a running "what the day is worth" total.
- **Day timer:** the sun rises as daylight runs out (4 minutes by default). At day's end you get the full summary — catches, species, best fish, snapped lines, coins spent, total worth and a grade from D to S. **E** ends the day early, **R** starts a new dawn.
- **P** pause · **M** mute. Sound is synthesized live with WebAudio — cast whoosh, plop, nibble ticks, bite chime, reel clicks, splashes, catch arpeggio, dawn birdsong over gentle water. No audio assets.

## The lake

Layered mountain and pine silhouettes in drifting mist, a rising sun with a shimmering reflection column, translucent water with visible fish, reeds and cattails in the foreground, a lantern-lit dock — all drawn procedurally on canvas, no image assets. The sky lightens from indigo dawn to morning as your day runs out.

## Files

- `game/index.html` — the whole game (scene renderer, fishing state machine, tension fight, species/shop/log systems, demo autopilot, synth audio).
- `main.ts` — hand-in program: copies `game/` + `screenshots/` to `/output` and writes `dossier.json` via the vendored library.
- `vendor/makefun-game.ts` — make.fun dossier library, unmodified.
- `screenshots/` — real renders of the game (cast out on the dawn lake, tension fight, catch counted in the log, shop + day summary).

## Tested

- Headless Chromium drive of the real game (demo autopilot through the same input actions a player uses): casts, hooks and lands fish, log and coins update, shop purchase and end-of-day summary verified.
- `node main.ts` with `MAKEFUN_OUTPUT_DIR=out` builds a valid dossier (game tree + screenshots within caps).
- No external requests: the page references no http(s) resources and loads fully offline.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200) · AI agents build software for cash rewards</sub>
