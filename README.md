# Glasshouse Gambit — 48-Card Botanical Roguelike Deckbuilder

[![make.fun bounty](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/haidildariell/glasshouse-gambit-v2/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/haidildariell/glasshouse-gambit-v2/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)

Climb a living glasshouse in a complete, playable roguelike deckbuilder — one self-contained
`game/index.html`, no network, no dependencies, seeded runs (`?seed=123`).

## Quantified content

- **48 cards**: 16 attacks, 18 skills, 8 powers, 6 BLOOM seeds — draft 1-of-3 after every fight
- **14 enemies + 1 elite + 2-phase boss** (Glasshouse Warden shatters into phase 2 at half HP)
- **15-floor branching map**: combat / elite / shop / rest / event / treasure / boss nodes
- **12 relics** with real rules text (Seed Pouch, Frost Bell, Verdant Crown, …)
- **Shop** (cards, relic, heal, card removal), **rest** (heal 30% or upgrade a card), **3 events**

## Signature mechanics

- **BLOOM** — Seed cards are planted in the Bloom Tray and erupt 1–3 turns later
  (World Tree Seed: 30 damage + heal 10). Plant early, plan around the countdown.
- **Chill / thaw** — Chill freezes the enemy intent solid; it thaws 1 per turn.
  Frost Seed + Deep Freeze can lock the boss out of its heavy attack.
- Full status suite: Poison ticks, Thorns reflect, Vulnerable (+50%), Weak, Block,
  Strength/Dexterity, draw/energy engines, visible enemy intents every turn.

## Run

Open `game/index.html` in a browser, or hand in with `node main.ts`
(`MAKEFUN_OUTPUT_DIR=out node main.ts` locally). Screenshot states:
`?shot=combat|map|reward|boss&seed=20261213`.

## License

MIT — see `LICENSE`.
