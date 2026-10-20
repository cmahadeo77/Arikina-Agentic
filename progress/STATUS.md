# Status - Arikina-Agentic

_Last reviewed: 2026-10-20_

Thesis and module map for Arikina's agentic B2B ingredient-sourcing stack. This repo is the umbrella overview; implementation lives in the linked module repos.

## Components

| Component | State | Notes |
|---|---|---|
| Thesis + stack overview (README) | Done | Discovery -> COA validation -> formulation -> PO -> stablecoin settlement |
| discovery/ | Implemented elsewhere | See `ingredient-sourcing-agent` (discovery agent wired) |
| coa-validation/ | Implemented elsewhere | See `formulation-sourcing-automation` (`coa_parser.py`, `coa_validator.py`) |
| formulation/ | Implemented elsewhere | See `formulation-sourcing-automation` (`formulation_engine.py`) |
| payments/ | Implemented elsewhere | See `stablecoin-b2b-sourcing` (USDC escrow, Circle onramp) |
| orchestrator/ | In progress | Top-level cross-module orchestration not yet built |

## Known gaps

- Module directories listed in the README are not in this repo yet; code currently lives in sibling repos.

## Next up

See **M1 - Wire the umbrella repo** in [ROADMAP.md](ROADMAP.md).
