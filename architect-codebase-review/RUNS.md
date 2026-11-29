# Run Log — architect-codebase-review

## Runs

The November 28, 2026 entries are actual manual skill invocations against isolated fixture roots using the skill changes in this review. Local report paths follow `docs/review/evidence-2026-11-28/<lowercase-case-id>/docs/architecture/review/2026-11-28-<lowercase-case-id>-codebase-architecture.html`. The fixture inputs and reports are kept in the ignored workspace directory. The operator confirmed the scenario diagrams and standard save location. The recorded cases met their expected judgments.

| Date | Codebase | Duration (approx) | Diagrams generated | Findings count | Notes / failures |
|---|---|---|---|---|---|
| 2026-11-28 | CB-V1-A — DEV and TEST startup configuration | Unmeasured | 4 | 24 | Deployment caption identifies configuration only. Startup and runtime health remain unknown. |
| 2026-11-28 | CB-V1-B — Add one timestamped DEV Worker record | Unmeasured | 4 | 24 | Only DEV Worker polling is observed at 14:00 UTC. Other configured units and general readiness remain unverified. |
| 2026-11-28 | CB-V2-A — Invoice SELECT by ID | Unmeasured | 4 | 24 | Ledger reads the amount. The writer and lifecycle owner are unresolved. |
| 2026-11-28 | CB-V2-B — Add contractual permission to update the amount | Unmeasured | 4 | 24 | The permission, SELECT implementation, and unknown owner are separately identified. |
| 2026-11-28 | CB-V2-C — Replace permission with a scoped authoritative-writer clause | Unmeasured | 4 | 24 | Ledger has contractual responsibility after approval. The report leaves the implemented writer and wider ownership open. |
| 2026-11-28 | CB-V3 — Configuration, saved index, two import pairs, liveness-only probe | Unmeasured | 4 | 24 | Deployment is configured. Two indexed cycles include type imports; source confirms one value-import cycle. Readiness advice exercises stopped and resumed polling and leaves the threshold open. |

## Known Failure Modes

*(Populate after observing failures during runs. Format: date observed, input that triggered it, description of failure, workaround if any.)*
