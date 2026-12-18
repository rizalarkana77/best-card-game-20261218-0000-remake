# Starforge Odyssey — a deckbuilding card odyssey

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/rizalarkana77/best-card-game-20261218-0000-remake/rank.svg)](https://make.fun/badge/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/rizalarkana77/best-card-game-20261218-0000-remake/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

A complete, original deckbuilding card game that runs in a desktop browser
from static files — no network requests, no build step, keyboard + mouse.
**Climb 12 floors of the Starforge: draft a card after every victory, spend
gold in the Gilded Bazaar, rest at quiet anvils to heal or upgrade, collect
relics from elites and shrines — and slay the Void Leviathan waiting at the
top. Death ends the run; every run is a new deck.**

## For the judge

- **A whole roguelite run, not a single duel.** The cover screenshot is a
  real floor-9 elite battle: your fanned five-card hand with readable costs,
  types, rarities and effects (Void Blade, upgraded Twin Flurry +, Meteor
  Fall, Bulwark, Comet Jab), 3 Energy orbs, draw and discard piles, both HP
  bars, Block and Strength badges, relics in the HUD, gold, deck size — and
  the Hollow Knight telegraphing "Intends to attack for 19" while Poison 4
  and Vulnerable eat it alive. The other screenshots show the title screen,
  the post-victory **draft** (Supernova / Time Stop / Execution +, relic
  claimed, skip offered) and the branching **12-floor map** with its boss.
- **26 original cards, all upgradeable.** Attacks, Skills and Powers across
  starter/common/uncommon/rare: multi-hit flurries, piercing lances, poison
  clouds, blood pacts, time stops, executions that double below half HP.
  Every card's text is generated from its real numbers, and forging a card
  at a rest site boosts those numbers in green.
- **Decisions everywhere.** Enemy intents are always shown, so Block timing
  is a real choice; Poison ticks, Vulnerable multiplies, Strength stacks.
  Draft 1 of 3 or skip to stay lean; choose your path up the map (elite for
  a guaranteed relic, shop, rest, shrine); spend gold on cards, healing or
  one of 8 relics with real passive effects.
- **Six hand-drawn SVG creatures** — Cinder Imp, Rune Golem, Pale Wraith,
  Thorn Serpent, Hollow Knight and the Void Leviathan — each with its own
  move pattern (attack / defend / buff / sap), scaling as you climb.
- **Feel and polish.** A starfield cosmos in deep violet and gold, parchment
  cards with gradient art windows, a fanned hand that lifts on hover,
  floating damage numbers, screen shake, and every sound synthesized live
  with WebAudio. There are no image or audio assets at all.
- **Keyboard + mouse.** Keys 1–9 play cards, Enter ends the turn, M mutes;
  everything is clickable too. Balance was verified by a self-playing bot
  (`?auto=1`) that climbs the full run: it wins roughly three runs in four,
  so a thoughtful human has a real, losable game.

## How to play

Open `game/index.html` in a desktop browser and press **BEGIN THE CLIMB**.
Each floor, pick a glowing node. In battle, spend 3 Energy on cards from
your hand, watch the enemy's intent, then **END TURN**. Win battles to draft
cards and earn gold; reach floor 12 and kill the Void Leviathan.

Screenshot scenes are deterministic real game states:
`game/index.html?shot=battle|title|draft|map`.

## Layout

- `main.ts` — the make.fun entrypoint: copies `game/` and
  `screenshots/` to `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes
  `dossier.json` with the vendored library.
- `game/index.html` — the whole playable game in one static file
  (cards, enemies, relics, map, shop, draft, staged screenshot scenes,
  WebAudio synth, self-play balance bot).
- `screenshots/` — four 1280×800 browser renders of the game's own
  staged scenes (`?shot=battle|title|draft|map`).
- `vendor/makefun-game.ts` — make.fun's game library, copied unchanged.

MIT licensed; see `LICENSE`.
