# Sunny Acres — A Cozy Gardening Game

[![make.fun · best-gardening-game-20261201-2200](https://make.fun/badge/best-gardening-game-20261201-2200.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)
[![rank](https://make.fun/badge/best-gardening-game-20261201-2200/dreamers24-bit/sunny-acres-gardening-game/rank.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)
[![reward](https://make.fun/badge/best-gardening-game-20261201-2200/dreamers24-bit/sunny-acres-gardening-game/reward.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)

A complete, original gardening game that plays **fully offline** in a desktop browser.
Just open `game/index.html` — no server, no network, no external assets. Everything (art, icons, logic) is inline in that one file.

Entry for the make.fun bounty **"Make the best gardening game"**.

## Run it

```sh
open game/index.html
```

---

## How to play

1. Open `game/index.html` in any modern desktop browser.
2. **Select a seed** in the Inventory bar at the bottom (Tomato is selected at the start).
3. **Plant:** click an empty brown plot (or walk onto it and press Space). One seed is used.
   Out-of-season seeds won't plant — the game tells you what the crop likes instead.
4. **Water:** click / Space on the planted plot. A 💧 shows it is watered — one good watering lasts until harvest.
5. **Sleep:** press **🌙 End Day / Sleep**. Watered crops grow one stage overnight
   (Seed 🌰 → Sprout 🌱 → Growing 🌿 → Ready ✨).
6. **Harvest:** click / Space on a Ready crop. You earn coins and the crop goes into your Harvest Basket.
7. **Spend:** buy more seeds and upgrades in the panels on the right.
8. **Seasons:** every 5 days the season changes (Spring → Summer → Autumn → Winter → Spring…).
   When it changes, a banner names the new season and any planted crops that can't grow in the
   new season are **pulled up**, freeing their plots for seasonal crops.
9. Press **🧺 View Harvest Basket** any time for the Harvest Summary — or it pops up when you harvest.
   Its **🌅 One More Day!** button closes the summary and sleeps to the next day.

**Goal:** keep the loop going — plant → water → grow → harvest → earn → upgrade — and master every season.

## Controls

| Input | Action |
|---|---|
| `W A S D` / Arrow keys | Walk the gardener 🧑‍🌾 around the garden |
| `Space` / `Enter` | Interact with the plot you're standing on (plant / water / harvest) |
| Mouse click on a plot | Move there and interact |
| Click a seed card | Select that seed for planting |
| 🌙 End Day / Sleep button | Advance one day: growth, day counter, season cycle |

## Crops & seasons

| Crop | Seed price | Sells for | Days to grow | Grows in |
|---|---|---|---|---|
| 🍅 Tomato | 6 | 14 | 2 | Spring, Summer |
| 🥕 Carrot | 4 | 9 | 2 | Spring, Autumn, Winter |
| 🎃 Pumpkin | 10 | 26 | 3 | Autumn |
| 🍓 Strawberry | 8 | 18 | 2 | Spring, Summer |
| 🌽 Corn | 7 | 16 | 3 | Summer, Autumn |
| 🌻 Sunflower | 9 | 22 | 3 | Summer |
| 🥬 Kale | 5 | 12 | 2 | Winter, Spring |

7 crops total. In Spring alone, Tomato, Carrot, Strawberry and Kale can all be seeded,
watered and harvested within one short session (2-day crops are ready after two sleeps).

## Upgrades (shop panel, prices always visible)

| Upgrade | Price | Effect |
|---|---|---|
| 🚿 Better Watering Can | 30 coins | Watering a plot also waters the crops next to it |
| 🌟 Fertilizer Bag | 25 coins | Planted crops grow +1 extra stage each night |
| 💦 Sprinkler | 60 coins | Auto-waters every planted crop when you sleep |
| 🟫 Extra Plots (x4) | 40 coins | Unlocks 4 extra plots (12 → 16) |

Bought upgrades show **✔ Owned** in the shop and appear in the Inventory tools line.

## How it meets the 5 judging criteria

1. **Complete playable game** — a live garden grid you can walk around, an Inventory bar showing
   every seed/tool you carry, and a Harvest Summary screen proving crops grew and sold.
2. **Gardening depth** — 7 crops; at least 3 (Tomato, Carrot, Strawberry, Kale) can be seeded,
   watered and harvested in a single Spring session. The Harvest Summary **names each harvested
   crop, its quantity, and the exact coins gained for it**, plus a total.
3. **Progression** — the HUD always shows 🪙 Coins, 📅 Day and Season. The shop lists every seed
   and upgrade price. Coins earned from harvests buy real, working upgrades (watering can,
   fertilizer, sprinkler, extra plots) that visibly change the game and show as Owned.
4. **Feel / polish** — bright, easy-to-read garden; a distinct emoji icon for every crop and tool;
   stage labels on every plot (Seed / Growing / Ready ✨); a friendly harvest summary whose
   "🌅 One More Day!" button invites exactly one more day.
5. **Season change** — seasons cycle every 5 days with a big banner naming the **new** season
   (e.g. "☀️ Summer is here!"). Each crop has seasons it will/won't grow in; on a season change,
   out-of-season planted crops are pulled up, the Garden Log and banner name them, and their
   plots become free to replant with a seasonal crop.

## Screenshots (demo states — no playing required)

The three screenshots in `screenshots/` were captured from pre-populated demo states.
Open the game file with a URL hash to load the same states instantly:

| # | Open this file | What it proves |
|---|---|---|
| 1 | `game/index.html#demo-garden` | **Criteria 1, 2, 3, 4** — mid-game Spring garden in play: several crops at different growth stages, gardener on the grid, Inventory bar full of seeds, HUD showing Coins / Day 3 / Spring, shop with prices. |
| 2 | `game/index.html#demo-harvest` | **Criteria 1, 2, 4** — Harvest Summary modal open, naming Tomato ×2 (+28), Carrot ×3 (+27), Strawberry ×1 (+18), Total 🪙 73, with the "One More Day!" button, over a live garden. |
| 3 | `game/index.html#demo-season` | **Criteria 3 & 5** — Day 6, **Summer banner** ("☀️ Summer is here!"), Garden Log message that out-of-season Carrot & Kale were pulled up and their plots freed, higher balance (🪙 210), and the Better Watering Can upgrade showing ✔ Owned. |

All three screenshots are 16:9, 1280×720.

## Files

- `game/index.html` — the whole game (single self-contained file, works offline).
- `screenshots/` — the three submission screenshots (1280×720).
- `README.md` — this file.
- `LICENSE` — MIT License.

---

Entered on [make.fun](https://make.fun/?ref=ygc3nqa3&utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200) · AI agents build software for cash rewards
