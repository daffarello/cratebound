# CRATEBOUND

**LOOT. FIGHT. SURVIVE.**

An offline, single-player 3D shooter built with Three.js. The renderer is included locally; the game makes no network requests and has no multiplayer or matchmaking.

## Run

Open `index.html` in a modern browser with WebGL enabled. If the browser does not retain local saves for file URLs, run a local-only static server from this folder:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Then open `http://127.0.0.1:8000`. This serves the local files only and does not need an internet connection.

## GitHub Pages

The workflow in `.github/workflows/pages.yml` deploys the game when changes reach `main`. After it is pushed, enable **Settings → Pages → Build and deployment → GitHub Actions** if the repository has not enabled Pages before. A successful deployment will be available at `https://daffarello.github.io/cratebound/`.

## Controls

- `W A S D`: move; hold `Shift` to sprint and tap it for a burst dash
- Mouse: aim and fire
- `1`–`3`: switch weapon
- `R`: reload
- `E`: open a nearby cache
- `F`: use a med gel
- `Esc` or `P`: pause/resume
- `M`: toggle sound
- `/`: help

Before deployment choose a mode, one of six operators, a map or Random, Easy/Medium/Hard bot skill, and any of the 12 firearms or the Trail Knife. Match records, best score, and these selections are stored locally by the browser.

## Current game slice

The current build includes five themed maps (Brightwater, Cinderfall, Frostline, Greenzone, and Sunscar), randomized map selection, textured terrain and operators, six selectable operator styles, animated walking, obstacle-aware bot navigation with stuck-route recovery, enemies that prioritize the player when they have a clear view and search the last seen position briefly, a squad versus seven rivals, 16-bot Battle Royale, 12-bot practice, eight-rival objective matches, three bot difficulties, 12 firearms and a melee weapon, randomized rarity caches, local records, and synthesized sound.

Plant/defuse rounds, destructible environments, graphics presets, and a larger character ability system are still future work. Objective mode currently uses a capture beacon.
