# Pathfinder agent guide

Compact router. Load task-specific material, not history. [`DEVELOPER_REFERENCE.md`](DEVELOPER_REFERENCE.md) is optional.

## Route by task

| Task | Read first |
|---|---|
| Product/code change | [`docs/architecture.md`](docs/architecture.md), then changed files |
| Plan creation/review / “check this plan against repo standards” | [`docs/plan-quality-standard.md`](docs/plan-quality-standard.md); substantial plans use a sibling `.quality.json` and `npm run plan:quality -- --plan=<path>` |
| Cross-cutting schema/state/telemetry | [`docs/change-recipes.md`](docs/change-recipes.md), then owning topic doc |
| Periodic repository hygiene / “periodic hygiene check plan” | Execute [`docs/periodic-repository-hygiene.md`](docs/periodic-repository-hygiene.md) end-to-end from current `main`; it owns the recurring hygiene procedure |
| Naming / future rename | Cleanup is complete through Phase 15. Use [`docs/naming-and-vocabulary.md`](docs/naming-and-vocabulary.md) + [`docs/change-recipes.md`](docs/change-recipes.md); history: `npm run naming:status`. Do not reopen it. |
| UI/input/accessibility/rendering | [`docs/architecture.md`](docs/architecture.md), [`docs/ui-accessibility.md`](docs/ui-accessibility.md), [`docs/testing.md`](docs/testing.md) |
| Solver implementation | [`docs/solver-architecture.md`](docs/solver-architecture.md), [`modules/solver/README.md`](modules/solver/README.md), [`docs/solver-level-blindness.md`](docs/solver-level-blindness.md) |
| Solver correctness/cache/prune | [`docs/solver-correctness-hardening.md`](docs/solver-correctness-hardening.md), [`docs/solver-architecture.md`](docs/solver-architecture.md) |
| Solver optimization/research | [`docs/solver-optimization-workstreams.md`](docs/solver-optimization-workstreams.md), then [`docs/solver-research-operating-model.md`](docs/solver-research-operating-model.md) and the specialist doc for the current gate |
| Solver premise generation / sparse treatment queue | Start at the **Current premise-discovery priority** in [`docs/solver-optimization-workstreams.md`](docs/solver-optimization-workstreams.md), then [`docs/solver-premise-map-post-exhaustion-status-2026-10-01.json`](docs/solver-premise-map-post-exhaustion-status-2026-10-01.json) and [the no-stranding reconciliation](reports/2026-10-16-solver-research-queue-exhumation-reconciliation-001.md); do not mint a treatment from a descriptive premise |
| Solver workflow/evidence maintenance | [`docs/solver-evaluation-evidence.md`](docs/solver-evaluation-evidence.md), [`docs/solver-research-operating-model.md`](docs/solver-research-operating-model.md), then changed workflow/scripts |
| Solver experiment population / sample sizing | [`docs/solver-experiment-opportunity-sizing.md`](docs/solver-experiment-opportunity-sizing.md); use `experiment-opportunity-audit.mjs`; for repeated states/variants declare the parent/family `--independent-unit-field` and size between-unit claims on independent units |
| New/unregistered research question | [`docs/research-question-intake.md`](docs/research-question-intake.md); contextualize before minting an ID. Solver questions use `research-status-index --compact --query=<term>`; research-system questions route through existing method/hygiene/architecture owners |
| Existing solver research question / acquisition | `research:dossier -- --question-id=<id>`, then `research:acquisition-preflight` if needed; stable joins over lexical inference; no auto-generation |
| Solver research level generation / source choice | [`docs/solver-research-generation.md`](docs/solver-research-generation.md); `npm run research:generate-levels -- --list`; keep source blocks distinct and use `research:match-generation` only for outcome-blind matched selection |
| Solver research data / cross-evidence | Question-first: `research:dossier`; lower-level: `research:relations -- --list [--discover]`, `research-asset-query.mjs`; topology: [`solver-research-data-assets.md`](docs/solver-research-data-assets.md) |
| Solver budgets/allocation | Workstreams, then [`docs/solver-scheduling-policy.md`](docs/solver-scheduling-policy.md); add [`docs/solver-budget-determinism.md`](docs/solver-budget-determinism.md) when work/budget semantics matter |
| Solver evaluation/generalization | [`docs/solver-evaluation-evidence.md`](docs/solver-evaluation-evidence.md), then [`docs/solver-level-blindness.md`](docs/solver-level-blindness.md) |
| Variant/family research | [`docs/variant-level-research.md`](docs/variant-level-research.md) |
| Existing tool/workflow | `node scripts/tooling-census.mjs --compact --query=<term>`; broader map: [`docs/tooling-catalog.md`](docs/tooling-catalog.md) |
| Completed GHA research run | `npm run gha:fetch-result -- --run=<run-id>` (or `--workflow=<name>`); enumerate jobs/shards only if the standard result is incomplete |
| Prior experiment | `node scripts/research-status-index.mjs --compact --query=<term>`, then matched report/current authority |
| Deferred/reopen idea | [`docs/solver-future-work.md`](docs/solver-future-work.md) |
| Default-off disposition | [`docs/solver-opt-in-experiment-ledger.md`](docs/solver-opt-in-experiment-ledger.md) |
| Stress corpus | [`data/stress/README.md`](data/stress/README.md) |
| Validation choice | [`docs/testing.md`](docs/testing.md) |
| Push/PR finish line or red CI | [`docs/ci-preflight.md`](docs/ci-preflight.md), then the failing validator/owning authority |

Use [`docs/solver-research-post-naming-resumption.md`](docs/solver-research-post-naming-resumption.md) only for frozen pre-cleanup evidence.

## Working rules

1. Read the current authority and implementation before editing. Reports/archive/frozen migration evidence do not define current behavior or priority.
2. Treat the prompt as a goal, not an artificial file boundary. Do adjacent work when it materially completes the task; avoid unrelated cleanup.
3. Close the loop: rerun invalidated evidence and update owning authority when results change.
4. Use cheap discovery first: question intake for new questions; `tooling-census --compact`; `research-status-index --compact`; `research:dossier` for known IDs; `research-asset-query.mjs` for resources.
5. Audit cross-boundary propagation with [`docs/change-recipes.md`](docs/change-recipes.md).
6. Prefer branch/PR validation; use `main` for experiments only when branch execution is impossible and record why.
7. Before push, follow [`docs/ci-preflight.md`](docs/ci-preflight.md): ordinary `npm run ci:fast && npm run build`; deep solver `npm run ci && npm run build`. Do not use GHA as first deterministic feedback; promote recurring CI gotchas into a guard or owning procedure.
8. Do not weaken validation; root-cause invariant, CSP, architecture, referee, or type failures.
9. Source is TypeScript; `domain/`, `runtime/`, and `solver/` stay browser-free; `engineState` mutations use state actions.
10. Treat authority-size targets as maintenance guidance, not ordinary PR debt. Below `compactAtBytes`, do not compact, split, archive, or shorten a document solely for size. At/above the trigger, perform one coherent maintenance pass back toward `targetBytes` with substantial headroom.

## Solver research invariants

- [`docs/solver-optimization-workstreams.md`](docs/solver-optimization-workstreams.md) owns priority/state/gates, including premise-discovery priority alongside any bounded treatment gate. Specialist docs/reports refine a gate but do not reprioritize it.
- Queue reconciliation obeys the no-stranding invariant in [`docs/solver-research-operating-model.md`](docs/solver-research-operating-model.md): executable unresolved descendants cannot remain only in future-work, archaeology, plans, reports, overlays, or the question graph.
- Treat blockers as claim-scoped. Before obeying `wait`, `only after`, sample-minimum, recurring-producer, or architecture-order language, classify whether it protects soundness, inference, production promotion, tooling, or merely sequencing. Promotion thresholds do not automatically prohibit bounded read-only/disposable falsifiers. See [`reports/2026-10-16-solver-blocker-suspicion-audit-001.md`](reports/2026-10-16-solver-blocker-suspicion-audit-001.md).
- Use the smallest evidence that can decide the next gate. A clear negative closes the tested form unless materially new evidence changes the premise.
- Inventory existing provenance/capability/profile/variant/trace/manifest/exact evidence before generating more; searched joins add selection pressure.
- Before broad/sharded decision work, define the **opportunity population**, estimate its control-side rate, and size N from informative rows. Benefit-enriched and representative no-harm populations are separate.
- When opportunity/exposure is uncertain, run the smallest control-only/shadow pilot. Ceiling, low real participation, or zero opportunity blocks scale-up.
- Before a large matrix, run one representative **execution-family canary** under exact cap/flags/selector semantics and verify stop/accounting behavior.
- Resolve populations once: planning emits literal IDs/positions and execution consumes that exact plan.
- Persist arm/config provenance at solver invocation. A/B arms must prove semantic difference with unintended dimensions matched.
- Runtime telemetry may steer GHA packing/timeouts, never cold policy; persist the telemetry/fallback used.
- Derived features come from canonical helpers/schemas; assert row shape before filtering/stratifying.
- Level-blindness is not generalization. Cold policy cannot use identity, hints, known winners, historical per-level outcomes/cost, prior persistent per-level state, or variant outcomes. Solve-local derivations from current inputs are legal in principle; soundness/economics are separate.
- Use `workSpent` for cross-technique allocation; nodes are diagnostics, wall time is implementation cost, and new actions get no free additive budget.
- Treat weights/profiles/widths/directions/seeds/thresholds/budgets as configurations until evidence shows a distinct mechanism.
- Preserve provenance/evidence classes and independent units; report population, work envelope, selection, and role precisely.
- The large variant-family dataset stays off-main on `claude/variant-levels-solver-insights-tpk4qg`; use current `main` code with it mounted separately.

Detailed method/stop/promotion rules: [`docs/solver-research-operating-model.md`](docs/solver-research-operating-model.md). Evaluation/holdouts: [`docs/solver-evaluation-evidence.md`](docs/solver-evaluation-evidence.md).

## Autonomous execution and handoff

- Begin from current `main`, the owning authority, active PRs and actual consumers of the change. Discover prior work with the existing indexes and tools before reopening a concluded lane.
- Prefer completing a bounded, valuable change over producing another speculative plan. When the request is broad, choose the earliest verified dependency or cheapest informative discriminator; parallelize only truly independent work. Reconcile source after others merge.
- Distinguish **proved behavior**, **measured solver improvement**, **unconfirmed hypothesis** and **historical result** in commits and reports. Tests of a proposed mechanism must retain controls, work budgets, source/population provenance and independent confirmation rules; no silent cold-policy promotion.
- Finish with a runnable artifact or a conclusive disposition: focused tests, proportionate finish-line checks, updated single owning authority and a short PR/issue handoff stating changed paths, exact evidence, remaining uncertainty and next executable action. A blocked experiment should include the new evidence that would justify resuming it.
- Do not impose universal green-CI merge protection or extra mandatory bureaucracy in this solo-owner repo. Follow the applicable validation contract, disclose failing/unfinished checks, and use owner-directed merge judgment.

## Documentation hygiene

Optimize docs for **decision density**: state contracts/state/gates directly; keep chronology/debugging in dated reports/archive; replace stale claims instead of appending; give mutable facts one owner; consolidate overlapping live docs; preserve useful history before destructive consolidation.

## Context budget
`docs/agent-context-routes.json` centrally owns representative-route and authority size budgets. Each budget has a preferred steady-state `targetBytes` and a larger `compactAtBytes` maintenance trigger, normally 2x target. Run the silent finish-line check with:

```bash
node scripts/agent-context-budget.mjs --check
```

On PRs and normal local branches, `--check` scopes maintenance-trigger failures to changed authorities and affected required routes, so pre-existing debt cannot block unrelated work. Use `node scripts/agent-context-budget.mjs --report` during periodic hygiene or deliberate context maintenance, and `--check --full-check` for the hygiene finish line. Repository growth is acceptable; below `compactAtBytes`, size alone is not actionable debt. Do not spend ordinary PR effort trimming a healthy document merely because it exceeds `targetBytes`.

## Verification

Use the cheapest check that answers the iteration question, then the relevant finish-line gate.

| Change | Default finish line |
|---|---|
| Normal code | targeted tests, then `npm run ci:fast && npm run build` |
| Solver search/orchestration/repair/diversification | targeted correctness + `npm run ci && npm run build`; research claims also follow population/work/confirmation rules |
| Solver routing/scheduling/configuration | experiment preflight + opportunity audit; execution-family canary; fixed/shared work envelope; current reach/marginal value; proportional independent confirmation/transfer |
| Browser/UI | focused Playwright; `npm run ci:full` for broad browser confidence, plus `npm run build` if not already exercised |
| Solver hot path | targeted probes + [`docs/testing.md`](docs/testing.md) solved-set/cost gates + `npm run ci && npm run build` |
| Hard prune/cache/correctness | [`docs/solver-correctness-hardening.md`](docs/solver-correctness-hardening.md) + soundness/referee/differential gates |
| Documentation | `npm run check:documentation-links` when possible, then the ordinary finish line before push |

`solver:regression --check` protects outcomes, not performance. GitHub Actions is execution infrastructure, not research evidence unless the exact run/protocol is reported.

References: [`docs/README.md`](docs/README.md). Research-report navigation: [`reports/README.md`](reports/README.md). Runtime-flow glossary: [`docs/command-glossary.md`](docs/command-glossary.md).

## Agent model attribution

For cross-project effectiveness comparisons, include a short footer in every agent-authored PR and issue, and in substantive PR/issue comments, reviews and existing handoffs:

- `Development model: <provider and exact model/version as exposed by the runtime>`
- `Agent session: <non-sensitive session identifier, if available>`
- `Contributors: <known other models and their material roles, if applicable>`

Use the actual runtime identifier, including the exact snapshot/version when exposed; otherwise state the known model and that the version is unavailable, or `unknown`. Never infer a model from writing style, agent name or a predecessor's identity. Preserve earlier attribution when taking over a PR and credit implementation, review, repair or integration separately. For authorized direct commits without a PR, use the same model attribution in the commit message. Never publish private session URLs, tokens or sensitive identifiers.

Apply prospectively in ordinary records; no historical backfill, new reports, telemetry, CI checks or merge gates. Usage and elapsed time are separate observations: record only actual available measurements with their scope in an existing session handoff, or leave them to the owner. Do not infer progress or cost from PR counts alone.
