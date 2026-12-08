# AGENTS.md

Guidance for coding agents working in this repository.

## What this repo is

Specification of the Anno 117 exchange format. The contract is `spec/format.md` with
`schema/anno117-exchange.schema.json`. Read them and `README.md` first.

## Commands

```
uv sync
uv run pytest -q
```

## Branches

`main` holds the specification, general findings and the conformance fixtures. Saves, derived configs, scripts, probes
and the accuracy analysis are on branch `evidence`. Do not add savegames, binary files, decoded savegame XML or
sample-specific evaluations to `main`.

## Rules

- A change to the wire contract updates `spec/format.md`, the schema and a fixture together.
- Within major version 1, changes only add optional fields or relax constraints.
- Documents state the current knowledge. No correction history, no "earlier version" notes. Avoid filler intensifiers.
- Source files are ASCII-only. Non-ASCII belongs in data only.
- Numbers in `docs/` are measurements of one sample game; they size errors and are not validated bounds.
