# Eternal Ascension: Gacha RPG Design

Design documents for **Eternal Ascension**, a mobile idle gacha roguelite RPG that combines dungeon runs, hero collection and an offline-productive kingdom.

> This repository is documentation only. There is no game code yet.

## Contents

| File | What it covers |
| --- | --- |
| `game_design_document.md` | Short concept pitch: core concept, USPs, gameplay loops |
| `complete_game_design.md` | Full design (part 1): overview, mechanics, characters, combat, progression |
| `complete_game_design_part2.md` | Full design (part 2) |
| `complete_game_design_part3.md` | Full design (part 3) |
| `Advanced-Monetization-&-Psychology-Strat.md` | Monetization and player-psychology strategy |
| `AGENT-INITIALIZE.prompt` | Prompt used to start an AI-assisted analysis session |

Start with `game_design_document.md`, then read `complete_game_design.md` onward.

## Tests / CI

`tests/` holds a placeholder unit test, run on every push and PR by `.github/workflows/python-tests.yml`:

```
python -m unittest discover -s tests
```

## Roadmap

- Prototype the core dungeon loop
- Build the gacha and economy simulator to validate the monetization model
- Choose an engine and start a vertical slice

## License

MIT, see [LICENSE](LICENSE).
