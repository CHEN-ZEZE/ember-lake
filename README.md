# 🎣 Ember Lake — Fishing

A complete, offline browser fishing game. Open `index.html` in any modern
browser — no server, no build step, no network, no external assets.
Everything is drawn on canvas; sound is WebAudio synthesis; progress is
saved in `localStorage`.

## The loop

**Cast → Dive → Hook → Reel → Sell → Upgrade → Go deeper.**

1. **Cast** — hold the button (or `Space`) to charge the power meter,
   release in the green sweet spot. Farther casts dive faster.
2. **Dive** — the camera follows your lure **underwater**. Steer it with
   mouse, touch drag, or `A`/`D`; hold to sink fast, `W` to hover.
   Four depth zones hide different fish:
   - **The Shallows** (0–15 m) — sunlit, friendly panfish
   - **Kelp Forest** (15–40 m) — weeds, bass, trout, ghost koi
   - **The Deep** (40–80 m) — pike, sturgeon, muskellunge
   - **The Abyss** (80 m+) — near-black, glowing fish, legendaries

   Deeper = rarer and more valuable. Dodge fish you don't want — touching
   one may hook it. Your **Line** upgrade caps your depth
   (25 / 45 / 70 / 100 / 140 m).
3. **Hook** — curious fish approach the lure and bite, or press `E` /
   the Hook button when a fish is close. Junk (boot, can, sunken chest)
   can be hooked on purpose.
4. **Reel** — a vertical track appears. **Hold to raise the green catch
   bar, release to let it fall** (it has momentum). Keep the fish inside
   the green to fill the catch meter; outside, it drains — empty means it
   escapes. Fish move by species: smooth, darting, erratic, sinker,
   floater. Never let it leave the green for a **PERFECT** catch:
   Silver/Gold quality fish sell for 1.5×/2.5×.
5. **Sell & upgrade** — catches go in your **cooler**. Sell at the dock
   (🧺 button), then upgrade:
   - **Line** — max dive depth
   - **Rod** — bigger green catch bar
   - **Lure** — attraction radius + rarer fish drift closer
   - **Bait** — curious fish commit to the bite faster
   - **Cooler** — carry more fish per trip (5 / 8 / 12 / 18 / 25)

Complete the 25-species collection log (22 fish + 3 junk), chase catch
streaks, level up, and fish through changing weather and time of day —
dusk and rain make fish bolder, and the Abyss glows back.

## Controls

| Action | Mouse / touch | Keyboard |
|---|---|---|
| Cast / sink fast / raise bar | hold & release | `Space` |
| Steer lure | move / drag | `A` `D` or `←` `→` |
| Hover (slow sink) | — | `W` or `↑` |
| Hook / reel up | Hook button | `E` |
| Collection / pause / mute | HUD buttons | `C` / `P` / `M` |

## Tech

- `index.html` + `style.css` + `game.js` — vanilla JS, canvas 2D,
  pre-rendered painterly surface landscape, procedural underwater zones,
  particles, parallax silhouettes, depth-graded water, lamp glow in the
  deep. DPR-aware, responsive, works from `file://` fully offline.
- `tools/make-screenshots.py` regenerates the screenshots (PIL
  approximations of the live canvas).
- MIT licensed. No external assets, fonts, or network calls.

## Experience layer
- **Quests**: 3 active quests (catch / species / depth / earn / perfect / sell / streak) with HUD tracker, quest board (📜), claimable coin+XP rewards, auto-refill.
- **Daily bounty**: one target species per day for bonus coins.
- **Events**: golden fish (timed, ×5), deep silhouette sightings, mid-day weather shifts, golden hour ×1.5 (17:00–19:00), treasure/junk surprises.
- **Combo**: consecutive catches multiply value up to ×5; escape breaks the combo.
- **Progression**: level-up banners with unlocks, collection milestones (5/10/15/20/25 species), NEW RECORD weight banners.
- **Catch moment**: slow-mo leap, rarity rays, coin fountain to the HUD, record/combo/golden breakdown on the catch card.
- **Ambience**: procedural pentatonic music (🎵 toggle), birds by day, crickets at dusk, visible day cycle.
- **Guided start**: objective line always shows the next step (cast → steer → hook → reel → sell → upgrade), then daily/quest objectives.
- **Misty Falls**: second location unlocked at Level 3 (🗺️) — waterfall, mist, trout/koi/bass-heavy species mix.
