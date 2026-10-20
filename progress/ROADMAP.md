# Roadmap - Arikina-Agentic

_Last updated: 2026-10-20_

## M1 - Wire the umbrella repo

- [ ] Add links from each module row to its implementing repo
- [ ] Add an architecture diagram showing data handoffs between modules
- [ ] Decide: git submodules vs. monorepo vs. links-only

## M2 - Cross-module orchestrator

- [ ] Define shared state schema (PO, COA result, payment status)
- [ ] Build orchestrator that calls discovery -> COA validation -> escrow release
- [ ] End-to-end demo with one real ingredient (e.g., castor oil)

## M3 - Data flywheel

- [ ] Persist supplier reliability + COA pass/fail history
- [ ] Surface metrics dashboard
