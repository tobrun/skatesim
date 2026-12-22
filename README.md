# Skatesim

One prompt, one game, many AI models.

This project collects vibecoded versions of the same 3D arcade skateboarding game.
Each version is built by a different AI model from the same prompt, which is stored in [PROMPT.md](PROMPT.md).
Putting the results side by side gives a feel for how AI models improve over time.

This is a fun side project, not a real benchmark.
There is no scoring or controlled setup, and a single attempt per model says little about its average result.

## The game

The prompt asks for a browser game inspired by the combo-driven skate games of the late 90s, built with TypeScript, Three.js and Vite.
Players chain flips, grabs, grinds and manuals through two-minute runs in one compact level.
Arcade feel comes first: when realism and fun conflict, fun wins.
All names, characters, levels, art and audio must be original.

## How it works

Every version lives in its own repository.
That separation prevents contamination: a model should start from the prompt alone, without seeing another model's code or design choices.

To add a version:

1. Create a new, empty repository named `skatesim-<model>`.
2. Start a fresh session there with the chosen model and give it the contents of `PROMPT.md`, unchanged.
3. Add the repository here with `git submodule add <url>` and list it in the table below.
4. Add a gameplay and a pause menu screenshot to `docs/screenshots/` and add a row to the comparison.

## Versions

| Model | Game | Repository |
| --- | --- | --- |
| Opus 5.6 | Slipway | [skatesim-opus-5.6](https://github.com/tobrun/skatesim-opus-5.6) |
| GPT 6.4 Astra | Dock Riot | [skatesim-gpt-6.4-astra](https://github.com/tobrun/skatesim-gpt-6.4-astra) |
| DeepSeek V4.1 Flash 1214 | Rustline | [skatesim-deepseek-v4.1-flash-1214](https://github.com/tobrun/skatesim-deepseek-v4.1-flash-1214) |
| Qwen3.8 Flash Next | Dockburn | [skatesim-qwen3.8-flash-next](https://github.com/tobrun/skatesim-qwen3.8-flash-next) |

### Side by side

| Version | Gameplay | Paused |
| --- | :---: | :---: |
| **Slipway**<br>Opus 5.6 | [![Slipway gameplay: skater riding up a wooden quarter pipe in front of shipping containers](docs/screenshots/opus-5.6-gameplay.webp)](docs/screenshots/opus-5.6-gameplay.webp) | [![Slipway pause menu with six goals, beside a drained dock and a gantry crane](docs/screenshots/opus-5.6-paused.webp)](docs/screenshots/opus-5.6-paused.webp) |
| **Dock Riot**<br>GPT 6.4 Astra | [![Dock Riot gameplay: skater rolling through a shipyard at sunset with rails, crates and letters ahead](docs/screenshots/gpt-6.4-astra-gameplay.webp)](docs/screenshots/gpt-6.4-astra-gameplay.webp) | [![Dock Riot pause menu with six goals over the shipyard](docs/screenshots/gpt-6.4-astra-paused.webp)](docs/screenshots/gpt-6.4-astra-paused.webp) |
| **Rustline**<br>DeepSeek V4.1 Flash 1214 | [![Rustline gameplay: skater facing a wooden ramp on a pier at sunset, with goals and special meter on screen](docs/screenshots/deepseek-v4.1-flash-1214-gameplay.webp)](docs/screenshots/deepseek-v4.1-flash-1214-gameplay.webp) | [![Rustline pause menu over a blurred view of the pier](docs/screenshots/deepseek-v4.1-flash-1214-paused.webp)](docs/screenshots/deepseek-v4.1-flash-1214-paused.webp) |
| **Dockburn**<br>Qwen3.8 Flash Next | [![Dockburn gameplay: skater in front of barrels, a rail and a crane, with the debug panel open](docs/screenshots/qwen3.8-flash-next-gameplay.webp)](docs/screenshots/qwen3.8-flash-next-gameplay.webp) | [![Dockburn pause menu with the debug panel open](docs/screenshots/qwen3.8-flash-next-paused.webp)](docs/screenshots/qwen3.8-flash-next-paused.webp) |

Click a screenshot to view it larger.

### Get the code

The versions are included here as git submodules.
Clone everything at once with:

```sh
git clone --recurse-submodules https://github.com/tobrun/skatesim.git
```

Each version has its own README with controls and instructions for running it.
