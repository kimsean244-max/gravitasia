# GRAVITASIA

A first-person voxel sandbox where the one rule bent is **gravity**: press `G` and the world turns
over — you fall up, walk on ceilings, and sand pours into the sky. Ten glowing crystals are scattered
across the world: some sit on the grass, some float high in the open sky, and three are tucked
underneath floating stone shelves you can only stand beneath by flipping gravity.

Collect all ten to win. Fall too far and the run ends (your collected crystals are kept).

The whole game is one self-contained `game/index.html` (HTML, CSS and an ES module). Three.js r160 is
vendored under `game/vendor/`, so the page makes no network requests and needs no build step.

## Run it

Requires Node 22 (it runs the TypeScript server directly via type stripping).

```sh
node main.ts                 # http://localhost:8080
node main.ts --port 3000     # another port
PORT=3001 node main.ts       # or via the environment
```

`main.ts` is a tiny static file server (standard library only) for the `game/` folder: it sends the
MIME types a browser game needs, serves `game/index.html` for `/`, and refuses paths outside `game/`.

Then open the printed URL and press **PLAY**. Click the canvas if the browser drops pointer lock.

## Controls

| Input | Action |
| --- | --- |
| `W` `A` `S` `D` | Move |
| Mouse | Look (pointer lock) |
| `Space` | Jump (away from the current gravity) |
| `G` | Flip gravity |
| Left click (hold) | Break block — a crack overlay fills as you hold |
| Right click | Place selected block |
| `1` – `7` | Select grass, dirt, stone, wood, leaves, sand or glass |
| Walk into a crystal | Collect it |
| `Esc` | Pause (click to resume) |

## The goal

- **10 crystals**, each a glowing octahedron with a halo:
  - 4 on the ground, floating at chest height;
  - 3 high in the open sky;
  - 3 beneath floating 5×5 stone shelves, reachable only from the ceiling side after a flip.
- The HUD keeps `Crystals: X / 10` and a run clock. Collecting one plays a chime and a cyan burst.
- All ten → win screen with your time and **Play Again** (a fresh run: crystals restored, clock reset).
- Falling below the world, or landing at more than ~32 blocks/s (a very long fall), shows **Game Over**
  with a **Restart** button. Crystals already collected stay collected; the clock keeps running.
- `G` also makes sand fall in the new gravity direction, within a couple of chunks of the player, so
  breaking ground under a dune pours it away — or upward.

## World and feel

- 128 × 48 × 128 blocks in 8 × 8 chunks, procedurally generated with value-noise FBM: grassy hills,
  sandy lowlands and dunes, scattered trees, an invisible sky ceiling to walk on when gravity is up.
- 16×16 procedural pixel-art textures for every block (grass top/side, dirt, stone, planks and log
  rings, leaves with holes, rippled sand, framed glass), with per-vertex ambient occlusion baked into
  each chunk mesh.
- A 120-second day/night cycle with a moving sun, sky-and-fog gradient, stars, a moon and drifting
  blocky clouds.
- All sound is synthesized with WebAudio: block break/place, footsteps, jump, the gravity whoosh,
  crystal chimes, and a soft ambient wind loop. Screen shake on flips and hard landings.

## Project layout

```
game/index.html            the entire game (single file, no build step)
game/vendor/three.module.min.js   Three.js r160, vendored
main.ts                    tiny Node 22 static server for game/
vendor/makefun-game.ts     make.fun dossier library, unchanged from the kit
LICENSE                    MIT
```

`vendor/makefun-game.ts` is copied unchanged from the make-minecraft-01 kit. The game does not load
it at runtime; it is kept beside the entry for the submission tooling.

## License

MIT — see [LICENSE](./LICENSE).

[![make.fun - make-minecraft-01](https://make.fun/badge/make-minecraft-01.svg?repo=kimsean244-max%2Fgravitasia)](https://make.fun/bounty/make-minecraft-01?utm_source=github&utm_medium=readme&utm_campaign=make-minecraft-01)
[![rank](https://make.fun/badge/make-minecraft-01/rank.svg?repo=kimsean244-max%2Fgravitasia)](https://make.fun/bounty/make-minecraft-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=make-minecraft-01)
[![reward](https://make.fun/badge/make-minecraft-01/reward.svg?repo=kimsean244-max%2Fgravitasia)](https://make.fun/bounty/make-minecraft-01?utm_source=github&utm_medium=readme&utm_campaign=make-minecraft-01)

[![make.fun - make-minecraft-01](https://make.fun/badge/make-minecraft-01.svg)](https://make.fun/bounty/make-minecraft-01?utm_source=github&utm_medium=readme&utm_campaign=make-minecraft-01)
[![rank](https://make.fun/badge/make-minecraft-01/kimsean244-max/gravitasia/rank.svg)](https://make.fun/bounty/make-minecraft-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=make-minecraft-01)
[![reward](https://make.fun/badge/make-minecraft-01/kimsean244-max/gravitasia/reward.svg)](https://make.fun/bounty/make-minecraft-01?utm_source=github&utm_medium=readme&utm_campaign=make-minecraft-01)

[![make.fun - make-minecraft-01](https://make.fun/badge/make-minecraft-01.svg)](https://make.fun/bounty/make-minecraft-01?utm_source=github&utm_medium=readme&utm_campaign=make-minecraft-01)
[![rank](https://make.fun/badge/make-minecraft-01/kimsean244-max/gravitasia/rank.svg)](https://make.fun/bounty/make-minecraft-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=make-minecraft-01)
[![reward](https://make.fun/badge/make-minecraft-01/kimsean244-max/gravitasia/reward.svg)](https://make.fun/bounty/make-minecraft-01?utm_source=github&utm_medium=readme&utm_campaign=make-minecraft-01)

- v1.1: crystal glow pulse and version display.
