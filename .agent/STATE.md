# Project state — InnoForge

Bootstrap: 2026-12-13; based on repository README only. Reconcile against current Git on first use.

## Durable scope
Standalone Intent OS × InnoForge control plane and /forge console.

## Evidence and entry points
README.md; docs/product/innoforge-product-docs-index.md; apps/forge-server; apps/forge-console; tests/innoforge.

## Current checkpoint
README identifies standalone product repository, optional PXN bridge (simulated by default), Node/PostgreSQL prerequisites and local CI. No new runtime validation was performed in this bootstrap.

## Validation and blockers
Documentation bootstrap only. No application/experiment runs; current implementation status must be verified from the relevant source. No new research findings claimed.

## Next action
Check latest branch and current product index for the requested scope, choose one independently testable task and preserve optional PXN bridge compatibility. Use targeted tests and npm run local:ci when required.

## Handoff
Record only material changes, exact evidence paths, tests actually run and the next actionable item. Prefer existing indexed documents for historical decisions; keep this file compact.
