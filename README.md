# Winterwacht

![A wanderer in a red hood kneels at a campfire in the snow](.github/media/lager.jpg)

**A fire in the snow, a sword in an altar, and something frozen that waits beside it.**

Winterwacht is a short story with one boss fight, made with the engine [Skald](https://github.com/skaldengine/skald). A wanderer wakes at a camp, climbs a path, draws the sword and wakes the guardian of the frost. One scene, one opponent, three cutscenes: the smallest complete game of the demos, and the best one to read first.

| | |
|---|---|
| ![The guardian sits frozen among crystals of ice](.github/media/waechter.jpg) | ![The sword stands in the altar](.github/media/altar.jpg) |

All pictures are taken from the running game.

## Play it

**Without anything else, on Windows:** download [skald-winterwacht.zip](https://github.com/skaldengine/skald/releases/download/v0.0.1/skald-winterwacht.zip) (1.4 GB), unpack it and start the program. It is the game as built with Skald 0.0.1.

**From this repository**, to change it:

1. Get [Skald 0.2.1](https://github.com/skaldengine/skald/releases/tag/v0.2.1), unpack it and add its folder to your `PATH`. Skald is an early alpha for Windows and needs a graphics card with mesh shaders and ray tracing: GeForce RTX 20, Radeon RX 6000, Intel Arc A or newer. So far it has only been tried on an Intel Arc A750. `skald doctor` says whether your computer can run it.
2. Clone this repository and fetch the models, textures and sounds. They are too large for Git, so they are in a release of the engine. The script needs Python 3.11 or newer, downloads 3.2 GB and unpacks the 2.5 GB this game uses:

   ```sh
   git clone https://github.com/skaldengine/winterwacht
   cd winterwacht
   python art/assets.py
   ```
3. Start. The first time the engine prepares the models, which takes a few minutes and space in `cache/`:

   ```sh
   skald play
   ```

| Action | Keyboard and mouse | Gamepad |
|---|---|---|
| Move, look | WASD or arrows, mouse | Sticks |
| Attack, heavy attack | Left, right mouse button (or J, K) | West or RB, North or RT |
| Dodge | Space | East |
| Lock on | Q, Tab or middle mouse button | Right stick click |
| Use | E or Enter | South |
| Heal, block | R or H, F | – , LB |
| Sprint, walk | Shift, left Alt | Left stick click or LT, – |
| Skip a cutscene | Hold Space or Enter | Hold South |
| Pause | Esc or P | Start |

## Change it

```sh
skald dev      # every saved file appears in the running game
skald edit     # or work in the editor
skald check    # is every file valid?
skald test     # the bots play the game
```

| Look at | To see |
|---|---|
| [`scripts/winterwacht.luau`](scripts/winterwacht.luau) | How the main script of a scene stays short and requires its parts from `scripts/winterwacht/` |
| [`scripts/waechter.luau`](scripts/waechter.luau), [`characters/waechter.toml`](characters/waechter.toml) | A boss written by hand |
| [`scripts/hud.luau`](scripts/hud.luau) | Life, stamina and prompts |
| [`cutscenes/`](cutscenes) | Cameras, words and moves on one timeline |
| [`bots/kaempfer.luau`](bots/kaempfer.luau), [`bots/steher.luau`](bots/steher.luau) | A bot that plays the story and wins, and one that does not defend itself |

File names and comments are German. The [table of German words](https://github.com/skaldengine/skald/blob/main/docs/en/getting-started.md#german-words-you-will-meet) helps. [AGENTS.md](AGENTS.md) has the way to work for coding agents, `skald docs` the whole manual.

### How the models were made

The programs in `art/` make them all. You do not have to run them. They need Python 3.11 or newer with `numpy`, `scipy` and `pillow`.

| Program | Makes |
|---|---|
| `art/terrain.py` | Terrain, mountains and the height map |
| `art/arena.py`, `art/ruine.py`, `art/arena_layout.py` | The arena and what stands in it |
| `art/wanderer.py`, `art/waechter.py` | The hero and the guardian |
| `art/textures.py`, `art/klang.py` | Texture sets, sound effects and music |
| `art/sword.py`, `art/engraving.py`, `art/nature_assets.py`, `art/export.py` | Sword, logs, rocks and plants, in Blender |

## Sources and licences

[Apache License 2.0](LICENSE), for the code, the texts and all models, textures and sounds. The programs in `art/` computed them, nothing was taken from others.
