# Run Log — architect-design-review

## Runs

The November 28, 2026 entries are actual manual skill invocations against isolated fixture roots using the skill changes in this review. Local report paths follow `docs/review/evidence-2026-11-28/<lowercase-case-id>/docs/architecture/review/2026-11-28-<lowercase-case-id>-design-architecture.html`. The fixture inputs and reports are kept in the ignored workspace directory. The operator confirmed the scenario diagrams and standard save location. The recorded cases met their expected judgments.

| Date | Spec | Duration (approx) | Diagrams generated | Findings count | Notes / failures |
|---|---|---|---|---|---|
| 2026-11-28 | DR-V1-A — Signing left open | Unmeasured | 2 | 23 | Release condition is open. Approval and a completed signature are distinct. |
| 2026-11-28 | DR-V1-B — Replace open clause with a signature requirement | Unmeasured | 2 | 23 | The Signing section establishes a design commitment. Verification and enforcement remain design questions. |
| 2026-11-28 | DR-V1-C — Add a conflicting release policy | Unmeasured | 2 | 23 | Both Signing and Release are cited together. The unsigned-release decision has no established precedence. |
| 2026-11-28 | DR-V2-A — Two Approval components; explicit audit relationship | Unmeasured | 3 | 23 | Application-to-process mapping stays open. Portal.Approval sends decisions to AuditQueue. |
| 2026-11-28 | DR-V2-B — Add the Support contract section | Unmeasured | 3 | 23 | BackOffice.Approval supports the expense decision process. The independently sourced Portal audit edge is retained. |

## Known Failure Modes

*(Populate after observing failures during runs. Format: date observed, input that triggered it, description of failure, workaround if any.)*
