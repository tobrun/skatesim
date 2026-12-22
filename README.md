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

## Versions

| Model | Game | Repository |
| --- | --- | --- |
| Opus 5.6 | Slipway | [skatesim-opus-5.6](https://github.com/tobrun/skatesim-opus-5.6) |
| GPT 6.4 Astra | Dock Riot | [skatesim-gpt-6.4-astra](https://github.com/tobrun/skatesim-gpt-6.4-astra) |

The versions are included here as git submodules.
Clone everything at once with:

```sh
git clone --recurse-submodules https://github.com/tobrun/skatesim.git
```

Each version has its own README with controls and instructions for running it.
