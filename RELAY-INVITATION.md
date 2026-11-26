# Relay Invitation — IBMT

**Imitation-Based Method Transfer**  
*From Bio-Inspired Imitation to Hierarchical Method Transfer and Growing Method Intelligence*  
**Research Project No. 100 · v0.1.0 (pre-release)**  
**Authors:** Sizhe Tan & GPT-Obot · **Initiated:** 2026-11-26  
**Planned license:** Apache-2.0; DOI and release date pending.

[README](README.md) · [Start here](START-HERE.md) · [Contents](CONTENTS.md) · [Open residuals](research/OPEN-RESIDUALS-AND-RELAY.md)

## 1. An invitation to collective method learning

We invite researchers, engineers, students and human–AI research teams to investigate how intelligence can move from imitation to controlled method transfer, and from validated transfer experience to reusable mechanisms for learning further methods.

IBMT is a specification-first research program, not a completed general intelligence system. Its first objective is a small, reproducible digital method-learning loop. Its longer-term objective is to test whether the ability to discover, generate, validate and transfer methods can itself grow.

A contribution need not implement the whole architecture. A precise counterexample, an independent replication, a better baseline, a corrected contract, or a carefully localized failure may be more valuable than a large speculative extension. We welcome negative results and alternative explanations.

## 2. What makes a contribution a relay?

A relay transfers a research result together with its conditions, provenance, evidence, limitations and remaining obligations. It makes the next investigation easier without requiring the next researcher to reconstruct the entire history.

The unit of contribution is a bounded, independently addressable research delta. It may concern a method, a witness, a validation case, a perspective, an operator or a scientific claim. A relay is not automatically a validated method, a qualified operator or an accepted repository change.

A question identifies an unknown; a residual localizes an unresolved obligation; a relay package organizes work on that obligation. These are distinct objects. Several questions may share a residual, and one residual may require several competing relay packages.

## 3. Choose a contribution route

| Contributor | Suggested starting point | Useful output |
|---|---|---|
| Software engineer | [SPEC-003](specs/SPEC-003-Hierarchical-Transfer-Kernel.md) | Reference implementation and conformance tests |
| Algorithm researcher | [EX-002](examples/EX-002-Binary-Search-Method-Transfer-Lab.md) | Stronger oracle, baseline or counterexample |
| LLM researcher | [SPEC-004](specs/SPEC-004-SI-LLM-Dual-Plane-and-Candidate-Fusion.md) | Independent candidate traces and matched-budget comparisons |
| Method-learning researcher | [IBMT-007](papers/IBMT-007-Growing-Transfer-Intelligence-CCC-and-MDT.md) | Candidate operators and held-out qualification |
| Formal reasoning researcher | [EX-004](examples/EX-004-Formal-Reasoning-and-Proof-Method-Transfer-Lab.md) | Proof certificates and finite countermodels |
| Domain specialist | [IBMT-008](papers/IBMT-008-Method-Learning-Closure-and-Domain-Boundaries.md) | Explicit domain contracts and validation plugins |
| Scientific reviewer | [Claims registry](research/STRUCTURAL-CLAIMS-REGISTRY.md) | Claim correction, evidence audit or replication |
| Documentation contributor | [Figure index](FIGURE-INDEX.md) | Semantic correction, accessible illustration or link audit |

Read only the material needed for your contribution. The [reading guide](START-HERE.md) provides alternative entry points. No familiarity with every earlier SI project is required.

## 4. Priority relay opportunities

The following identifiers are local to IBMT. They refer to proposed packages, not existing implementations, assigned teams or committed delivery dates. The authoritative allocation is in [OPEN-RESIDUALS-AND-RELAY](research/OPEN-RESIDUALS-AND-RELAY.md).

| Proposed package | Residuals | Expected contribution |
|---|---|---|
| RP-001-Kernel-Conformance | OR-001–004 | Deterministic kernel, relation witnesses and conformance report |
| RP-002-Digital-Closure | OR-005–006 | Two linked episodes, independent oracle and archival replay |
| RP-003-Comparative-Method-Discovery | OR-007–008, OR-015 | Generic reuse and alternative organization baselines |
| RP-004-Heterogeneous-Discovery | OR-009–010 | Live independent SI and LLM generation with cost accounting |
| RP-005-Perspective-and-Plane-Learning | OR-011, OR-017 | Perspective lifecycle and retrieval ablation |
| RP-006-Residual-to-Operator | OR-012, OR-019 | Candidate CCC, MDT or transfer operators and qualification evidence |
| RP-007-Growth-Qualification | OR-013 | Controlled held-out study of method-learning ability |
| RP-008-Domain-Plugins | OR-014, OR-020 | Additional digital plugin; optional separate grounding study |
| RP-009-Advanced-Transfer-and-Decision | OR-016, OR-018 | Operation transformations, composition or decision policy comparisons |

Prioritize RP-001 and RP-002 for the first integrated MVP. Literature review, counterexamples and fixture audits may proceed in parallel. RP-003 needs the reference kernel and validation harness; RP-004, RP-006 and RP-008 build on digital closure; RP-005 uses comparative discovery evidence; RP-007 depends on qualified operators from RP-006. RP-009 requires separate extension authorization and must not silently alter the fixed-operation kernel.

## 5. The minimum useful relay

A small contribution can be a single Markdown document plus a reproducible test. Include:

- The question, residual or claim addressed, with pinned source revisions where available.
- The exact task, input assumptions, expected behavior and observed behavior.
- The proposed delta or counterexample, with a minimal reproduction command or explicit reasoning.
- The oracle or evidence source, scope, resource usage and limitations.
- The remaining residual and suggested next step.

Do not inflate a small observation into a general claim. A negative result is useful even when it yields no immediate fix. An inconclusive result should preserve the missing information rather than be counted as a failure or success.

## 6. A bottom-up first contribution

Start with [EX-002](examples/EX-002-Binary-Search-Method-Transfer-Lab.md). Its operation `FindFirstEqual@1` returns the smallest matching index in a finite sorted sequence, or -1 if absent, under the declared comparator contract. For `[1, 2, 2, 2, 4]` and query `2`, the expected result is `1`, not an arbitrary matching position.

One useful relay is to reproduce the arbitrary-match mutant, preserve its observed output and compare it against an independent linear first-match oracle. Then propose a correction and test empty inputs, absent values, duplicate runs and invalid ordering. Keep invalid input and unsupported comparators distinct from valid negative search results.

A stronger relay implements the actual registry and directional tree witnesses rather than merely reproducing the fixture's authored counts. Compare the reference enumerator against an optimized version and retain truncation diagnostics. A further contribution carries the reviewed correction into a new snapshot and retrieves it in a second episode, while keeping the original snapshot replayable.

Do not claim a novel algorithm merely because binary search works on another ordered type. Compare against generic comparator-based reuse. This example is a tractable entry point into method-learning closure, not evidence of autonomous intelligence growth.

## 7. Suggested modular relay organization

Use the following layout only when the contribution warrants it. A single-file relay is equally welcome.

```text
relay/
└── RP-xxx-Short-Title/
    ├── README.md
    ├── RP-xxx-Research-Piece.md
    ├── specs/          # optional contract deltas
    ├── examples/       # optional executable fixtures
    ├── extensions/     # optional research extensions
    ├── research/       # evidence, hypotheses, residuals
    └── figures/        # optional reviewed illustrations
```

Use a provisional identifier until maintainers allocate a stable one. Avoid collisions with the nine proposed packages. Do not create empty directories merely to match the template. Keep generated data small, or provide a reproducible generator and integrity checks. The planned relay directory index will record accepted packages; this invitation does not establish that any package is already accepted.

## 8. A lightweight submission manifest

The following is an illustrative contributor-facing manifest, not a new normative schema. Preserve the canonical records required by SPEC-001–006 separately.

```yaml
package: RP-001-Kernel-Conformance
submission_id: null
status: proposed
base_release: v0.1.0
base_commit: null
contributors: []
residuals: [OR-002, OR-004]
claims: [C-004, C-008]
hypotheses: [H-001, H-003]
change_summary: null
scope: null
snapshot_refs: []
reproduction:
  environment: null
  command: null
  inputs: []
  oracle: null
  resource_budget: null
evidence:
  observations: []
  counterexamples: []
  limitations: []
  verdict: NOT_TESTED
human_ai_assistance: null
remaining_residuals: []
review_and_rollback: null
```

Replace nulls with actual information before requesting qualification; explicitly explain fields that do not apply. Do not invent commit hashes, execution results or approval records. A proposed package may remain incomplete while being discussed.

## 9. Evidence and conformance obligations

The six core specifications govern representation, organization, transfer, fusion, validation and relay. The [claims and evidence register](research/CLAIMS-AND-EVIDENCE.md) distinguishes definitions, propositions, bounded fixtures, empirical hypotheses and long-term vision. The [testable hypotheses](research/TESTABLE-HYPOTHESES.md) describe comparative research obligations.

For runtime contributions, resolve canonical identities, pin task and organization snapshots, retain directional witnesses, and enforce fixed operation and joint compatibility. Keep PASS, FAIL and UNRESOLVED distinct. Budget exhaustion is not evidence of absence. For execution, freeze the validation plan and preserve independent oracle results, including failures and inconclusive cases. Use the scoped verdicts VALIDATED, FALSIFIED, INCONCLUSIVE and NOT_TESTED as specified in [SPEC-005](specs/SPEC-005-Execution-Validation-and-Evidence-Contract.md).

For SI–LLM experiments, record model and prompt versions, exposure history, candidate provenance, semantic keys and implementation variants. Independence of generation is not independence of evidence. Account for both generators, fusion and validation costs. Use the [comparison baselines](research/BASELINES-AND-RELATED-WORK.md), and disclose any unmatched resources or missing comparator.

For growth claims, compare an original library, an expanded library, and the same expanded library plus qualified operators on fresh held-out tasks. Separate knowledge accumulation from the incremental contribution of operators. Report human-designed transformations as such; do not relabel them as autonomously learned operators.

## 10. Human–AI research and attribution

Human–AI collaboration is welcome. Contributors should disclose material AI assistance, model identity when known, generated code or data, and human review. Preserve relevant prompts or traces when feasible and lawful, with sensitive information removed. Never treat an AI explanation as independent empirical evidence simply because it is fluent.

Credit prior work, contributors, reused code and data. Distinguish original observations from reproduced results and literature-derived claims. Confirm rights and compatible licenses before submitting material. The planned project license is Apache-2.0; the final LICENSE and repository policies govern actual distribution. No new contributor agreement is established by this document.

Avoid private data, credentials, confidential prompts and unauthorized third-party materials. Execute untrusted generated code in an isolated environment with bounded resources. Robotics and physical-world studies require independent grounding, safety review and appropriate authorization; symbolic feasibility is not permission to actuate hardware.

## 11. Review, integration and rollback

A suggested review sequence is:

1. Check scope, provenance and reproducibility.
2. Check the relevant specification and claim dependencies.
3. Reproduce the observation or assess the derivation independently.
4. Localize discrepancies and preserve competing explanations.
5. Run regression tests and, where applicable, separate held-out qualification.
6. Record a reviewed decision and versioned delta with rollback references.

Possible review outcomes include request for clarification, acceptance as a bounded observation, acceptance as a qualified scoped delta, deferral, or rejection with reasons. Acceptance of a useful counterexample does not require acceptance of the proposed remedy. These are editorial review outcomes, not runtime verdicts or new residual lifecycle states.

Follow [SPEC-006](specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md) for residual states and structural updates. Keep original snapshots and evidence immutable. If a claim changes, use the [structural claims registry](research/STRUCTURAL-CLAIMS-REGISTRY.md) to trace affected dependencies. Do not erase negative evidence when a correction succeeds.

## 12. How to begin and submit

The planned repository is <https://github.com/sizhet/Imitation-Based-Method-Transfer>. Once its contribution channels are available, use a focused issue or pull request if enabled, or share a self-contained relay package with the maintainers through an announced channel. No active issue tracker, submission service or review turnaround is promised here.

Before starting a large implementation, describe the residual, intended scope and validation plan. Small counterexamples and documentation corrections can be submitted directly when channels permit. Avoid duplicating an existing effort without checking its scope; independent replication is encouraged when explicitly identified.

For first implementation priorities consult the [MVP roadmap](research/MVP-VALIDATION-ROADMAP.md). For speculative extensions consult [Future directions](FUTURE-DIRECTIONS.md). The first MVP ends at G2; advanced operation transfer, automatic organization evolution, live dual-plane comparison and operator growth remain subsequent research stages.

## 13. A shared research principle

> Start with imitation. Relax constraints deliberately. Validate every transfer. Preserve the residual. Qualify the next operator.

The aim of Collective Learning is not to maximize the number of contributions, but to increase the amount of trustworthy, reusable intelligence available to the next investigation. A relay is successful when it makes the next research step clearer, more reproducible or more effective—even if its central result is a well-established limitation.

We welcome independent approaches, critical comparisons and constructive disagreement. IBMT should evolve through evidence, not through loyalty to its initial architecture.
