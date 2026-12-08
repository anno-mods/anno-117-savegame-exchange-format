# Anno 117 exchange format

A tool-neutral JSON format for Anno 117 empire plans, used between the **anno-117-calculator**, the **Taludas Planner**
and tools that read Anno 117 savegames. Any tool can write it: a minimal valid file holds islands and building counts.
Unknown fields, regions, buildings and effects are preserved by every reader, so a round trip between tools loses
nothing and later game content survives.

Version 1.0. Files state `"formatVersion": "1.0"`; readers accept every 1.x and reject a higher major version.

## Contents

| Path | What it is |
| --- | --- |
| [`spec/format.md`](spec/format.md) | wire format: key catalog and semantics |
| [`spec/conversion-rules.md`](spec/conversion-rules.md) | how tools with different models convert |
| [`schema/anno117-exchange.schema.json`](schema/anno117-exchange.schema.json) | JSON Schema (draft 2020-12) |
| [`fixtures/`](fixtures/MANIFEST.json) | synthetic valid and invalid examples, indexed by `MANIFEST.json` |
| [`docs/spec/exchange-format-requirements.md`](docs/spec/exchange-format-requirements.md) | requirements and acceptance examples |
| [`docs/insights.md`](docs/insights.md) | measured facts and decisions |
| [`docs/findings/savegame-structure.md`](docs/findings/savegame-structure.md) | where each value lives in a savegame |
| `scripts/vendor.py` | copies schema and fixtures into a consumer repository |

## Using it in a tool

From a checkout of a release tag:

```
python scripts/vendor.py --dest <consumer>/vendor/anno117-exchange
```

The script copies `schema/` and `fixtures/` and writes `VERSION` with the commit and tag. The same command with
`--check` compares an existing copy.

## Checks

Requires [uv](https://docs.astral.sh/uv/) and Python 3.11 or newer.

```
uv sync
uv run pytest -q
```

## Trade flows

Readers take `trade.imports` as plan input; how a writer derives suppliers from routes is its own choice.
[`spec/format.md`](spec/format.md) describes the two derivations in use, hop chain and source to sink, and the trade
fixtures hold source-to-sink results. Third-party traders as suppliers are not part of 1.0; writers keep them in
`ext.<generator>`.

## Branches

`main` holds the specification. The `evidence` branch holds the material behind it: sample savegames and configs,
investigation scripts and the trade-flow accuracy analysis. Releases are tagged on `main` and contain no savegames.

## Licensing

MIT, see [`LICENSE`](LICENSE). It covers the documents and code written for this repo. Game data, texts and icons are
(c) Ubisoft. The saves and configs on the `evidence` branch are one player's game state and are not part of the MIT
grant.
