# Emberfall Vale

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/guixuanzhuang-netizen/open-world-game/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/guixuanzhuang-netizen/open-world-game/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

Entered in the [make.fun bounty: Make the best open world game](https://make.fun/bounty/best-open-world-game-20261224-0000).


A complete, original open-world game that plays offline in a desktop browser from static files.
One HTML file, all art drawn in code on canvas, sounds synthesized with WebAudio — no external
assets, no network requests, no build step.

![Cover](screenshots/1-vale-route.jpg)

## Play

Open `game/index.html` in Chrome, or serve the folder:

```sh
python3 -m http.server 8080   # then open http://localhost:8080/game/
```

- **WASD / arrow keys** — walk (the whole 4400×3100 vale is crossable on foot)
- **Shift** — run (stamina)
- **E** — hop in/out of the buggy, talk to townsfolk
- **M** — full map with landmarks, shards and the golden task route
- **Mouse** — HUD / sound toggle (🔊 top right)

## The world

Ember Town and its fountain plaza, Sunspire Tower, Lantern Harbor with boats and a sweeping
beacon, Windmill Hill, Crystal Hollow, Old Bramble Fort, Mirror Lake and Pinewatch Camp —
joined by a road network and two river bridges. A day/night cycle with dusk grading, passing
rain, cloud shadows, wandering townsfolk with names and lines, deer and sheep, and 26 ember
shards to gather.

## Tasks

A four-task story chain with a golden route drawn on the world and both maps, an edge-of-screen
objective arrow with distance, and coin rewards:

1. **A Parcel for the Tower** — carry Mira's ember-bread to Sunspire Tower.
2. **Shards of the Vale** — gather 5 ember shards.
3. **Light the Harbor** — reach Lantern Harbor (the buggy makes it a road trip).
4. **Home Before Dark** — return to Ember Town.

Then free-roam: finish the shard collection, visit every landmark, chase the sunset.

## Entry layout (make.fun)

- `main.ts` — Node 22 program that hands the entry in (copies `game/` + `screenshots/` to
  `/output`, writes `dossier.json` via the vendored library). Locally:
  `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
- `vendor/makefun-game.ts` — copied from the bounty kit, unchanged.
- `game/index.html` — the whole game.
- `screenshots/` — 4 real renders (`?shot=1..4` stages each scene in the game's own code).

## License

MIT — see `LICENSE`.
