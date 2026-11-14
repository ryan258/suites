# CLAUDE.md

Project instructions live in AGENTS.md — read it in full, it is canonical for this repo.

@AGENTS.md

## Core Architecture & Evidence Invariants

- **Engine Action Chaining**: Compose multi-step wave logic and tool execution through `portfolio_suites.chains` (`{"$from": <step_index>}`) across CLI, server, and web UI.
- **Pure JSON Evidence Receipts**: All evidence artifacts must be structured `.json` with schema validation and content-addressed fingerprints (embed markdown/HTML in string fields).
- **2-Tier Adapter Pattern**: Decouple fast offline schema/mutation probes (<500ms) from deep authentic subprocess runtimes (`--full`).
- **Fail-Closed Operations**: Never manufacture synthetic human approval tokens or alter donor checkouts without explicit delegation.

## Source change checks

Trace affected imports, callers, routes, templates, and focused tests with native repository searches and source reads before editing. Keep unresolved references explicit and follow Ryan's current verification instructions. Staging, commits, pushes, deployment, and publication require his explicit delegation of that action.
