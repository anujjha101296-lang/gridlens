# GridLens

**GridLens — Google Sheets clone with X-Ray recalculation engine (solo, 72h build)**

Live demo: https://anujjha101296-lang.github.io/gridlens/

## What is GridLens?

GridLens is a Google Sheets clone built solo in 72 hours. Its centrepiece is an X-Ray recalculation engine that makes spreadsheet computation visible: instead of treating formulas as a black box, GridLens shows exactly which cells depend on which, what recomputes when a value changes, and why.

## Blueprint summary

- **Hand-written formula parser** producing an AST for every formula.
- **Bidirectional dependency graph** linking precedents and dependents.
- **Dirty-cone incremental evaluator** using Kahn topological order, so only affected cells recompute.
- **Range nodes** to represent ranges efficiently in the graph.
- **Volatile quarantine** for volatile functions, kept apart from the deterministic graph.
- **Cycle detection** with clear reporting instead of silent failure.
- **Canvas-virtualised grid** for smooth rendering of large sheets.
- **X-Ray mode** visualising dependencies and recalculation live.
- **Benchmark dashboard** measuring recalculation performance.
- **Formula debugger** for stepping through evaluation.
- **300+ golden tests** checked against Google Sheets behaviour.

## Status

Round 1 blueprint submitted. Demo coming in Round 2 — see the live demo link above for the placeholder page.

Built solo by Anuj Kumar Jha.
