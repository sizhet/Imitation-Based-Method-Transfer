# IBMT Structural Relay Hub

**Imitation-Based Method Transfer (IBMT)**  
*From Bio-Inspired Imitation to Hierarchical Method Transfer and Growing Method Intelligence*  
Research Project No. 100 | v0.1.0 | Sizhe Tan & GPT-Obot

## 1. Purpose and status

This directory is the entry point for incremental research relays. Its purpose is to preserve transferable research intelligence: methods, evidence, counterexamples, localized residuals, structural deltas, and the paths through which they were discovered.

A relay is not simply another paper or a repository update. It is an addressable research contribution that enables a subsequent investigation to begin from a better-defined state of knowledge.

At v0.1.0, this README establishes the organization convention and proposed research queue. No RP implementation, completed relay, or autonomous learning capability is implied by the queue.

Start with the [research invitation](../RELAY-INVITATION.md), [open residuals](../research/OPEN-RESIDUALS-AND-RELAY.md), and [validation roadmap](../research/MVP-VALIDATION-ROADMAP.md).

## 2. The relay principle

A useful relay preserves both what has been learned and what remains unresolved. A negative result, a minimal counterexample, or a precise boundary correction can be as valuable as a successful new method.

The intended cycle is:

```text
Addressable residual or question
    -> bounded investigation
    -> observation and independent evidence
    -> localization and proposed structural delta
    -> review, regression and qualification
    -> versioned integration or explicit deferral
    -> next investigation
```

Localization is not necessarily causal attribution. A proposed delta is not an accepted change. A successful transfer is not evidence that method-learning ability has grown.

## 3. Proposed relay queue

The identifiers below are local to IBMT. They are reserved planning identifiers, not links to existing directories or assignments to contributors. Consult the open residual registry for the authoritative task scope.

| Relay | Research focus | Target gate | Initial deliverable |
|---|---|---|---|
| RP-001 | Kernel Conformance | G0–G1 | Reproducible schema, relation, joint-constraint and enumeration fixtures |
| RP-002 | Digital Closure | G2 | Two connected method-learning episodes with independent oracle and reviewed update |
| RP-003 | Comparative Method Discovery | G3 | Held-out comparison against exact reuse, generic reuse and alternative search organizations |
| RP-004 | Heterogeneous Discovery | G3 | Independent SI and LLM generation, exposure logs and matched-budget comparisons |
| RP-005 | Perspective and Plane Learning | G3–G4 | On-demand perspective and multi-plane experiments with cost and provenance ledgers |
| RP-006 | Residual-to-Operator | G4 | Candidate CCC, MDT or transfer operator with explicit contract and qualification tests |
| RP-007 | Growth Qualification | G4 | Controlled original-library, expanded-library and operator-enabled comparison |
| RP-008 | Domain Plugins | G5 | Frozen-core transfer experiments with additional executable domain plugins |
| RP-009 | Advanced Transfer and Decision | Post-MVP | Operation transformation, composition or decision-depth experiments |

RP-001 and RP-002 have first implementation priority. Other investigations may proceed independently, but must not silently expand the acceptance criteria of the first MVP. Gate labels are target milestones, not achieved results.

## 4. Residual-driven selection

Select a bounded problem from the [open residual registry](../research/OPEN-RESIDUALS-AND-RELAY.md), [open questions](../research/OPEN-QUESTIONS.md), or [testable hypotheses](../research/TESTABLE-HYPOTHESES.md). Record the affected claim and specification revisions before changing any implementation.

Prioritize a residual that blocks correctness, reproducibility or the next learning episode over a speculative architectural extension. Prefer a low-cost discriminating probe to a large implementation when the source of a failure remains uncertain.

New residuals are welcome. Give each a stable local identifier, provenance, scope and proposed discriminating test. Do not treat a budget-limited search or missing evidence as a negative finding.

## 5. Modular Relay Piece convention

Use a self-contained directory when the contribution warrants it:

```text
relay/
├── README.md
└── RP-xxx-Short-Title/
    ├── README.md
    ├── RP-xxx-Research-Piece.md
    ├── specs/
    ├── examples/
    ├── extensions/
    ├── research/
    └── figures/
```

This is a suggested layout, not a mandatory file inventory. A single Markdown document and a reproducible counterexample may be sufficient. Create subdirectories only when they contain useful assets. Keep executable fixtures and environment information with the relay or reference immutable versions in the implementation directory.

Use the local README to state the problem, status, entry points, dependencies, evidence and explicit leftovers. Reserve identifiers through review to avoid collisions. Do not renumber existing relays to reflect priority changes.

## 6. Minimum useful relay package

Every relay should identify:

1. **Target:** the residual, question, claim, hypothesis or specification being investigated.
2. **Baseline:** the pinned source snapshot, method contract, task context and relevant implementation version.
3. **Observation:** a reproducible result, counterexample or explicit structural derivation.
4. **Delta:** the proposed change, affected interfaces and compatibility implications; `none` is acceptable for an evidence-only contribution.
5. **Evidence:** oracle independence, test scope, resource limits, negative results and uncertainty.
6. **Explicit leftover:** unresolved issues, limits of applicability and a suggested next probe.

For computational experiments, include input fixtures, run commands, dependency versions, seeds where relevant, outputs and a resource ledger. For theoretical contributions, provide assumptions and reasoning sufficient for independent scrutiny.

## 7. Lightweight relay manifest

The following YAML is an illustrative submission convention, not a normative schema or a completed relay record.

```yaml
relay_id: RP-xxx
revision: 1
status: PROPOSED
title: Short descriptive title
targets:
  residuals: []
  claims: []
  hypotheses: []
base_snapshot: null
spec_revisions: []
contributors: []
origin: human_ai_collaboration
observation_refs: []
proposed_delta_refs: []
evidence_refs: []
resource_ledger_ref: null
regression_refs: []
held_out_refs: []
review_ref: null
rollback_ref: null
explicit_leftovers: []
next_probe: null
```

Replace placeholders with actual references before review. Never invent an evidence reference, commit hash, contributor or approval. Empty evidence fields do not establish a successful experiment.

## 8. Evidence and conformance boundaries

The six core specifications govern the current IBMT contract. A relay may propose a revision, but cannot silently override it.

- [SPEC-001](../specs/SPEC-001-Subject-SOS-Method-Schema.md): canonical Subject-SOS representation and identity.
- [SPEC-002](../specs/SPEC-002-Method-Cluster-and-Differential-Tree-Schema.md): organization snapshots and directional witnesses.
- [SPEC-003](../specs/SPEC-003-Hierarchical-Transfer-Kernel.md): fixed-operation transfer and joint admission.
- [SPEC-004](../specs/SPEC-004-SI-LLM-Dual-Plane-and-Candidate-Fusion.md): independent generation and provenance-preserving fusion.
- [SPEC-005](../specs/SPEC-005-Execution-Validation-and-Evidence-Contract.md): execution, independent validation and scoped evidence.
- [SPEC-006](../specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md): residual lifecycle, structural updates and qualification.

Keep structural admission distinct from execution validation. Preserve `UNRESOLVED` separately from `FAIL`, and `INCONCLUSIVE` or `NOT_TESTED` separately from `FALSIFIED`. Report candidate variants and provenance rather than counting repeated proposals as independent discoveries.

Use the [claims and evidence registry](../research/CLAIMS-AND-EVIDENCE.md) and [structural claims registry](../research/STRUCTURAL-CLAIMS-REGISTRY.md) to record the scope and maturity of evidence. Synthetic fixtures do not establish live comparative performance or generalization.

## 9. First relay: a two-episode digital closure

A practical entry route is [EX-002](../examples/EX-002-Binary-Search-Method-Transfer-Lab.md) and the [implementation guide](../implementation/README.md).

Episode 1 should expose a reproducible arbitrary-match defect under the fixed `FindFirstEqual@1` contract. The independent oracle must require the smallest matching index, not merely any matching index. Localize the residual, propose a correction, and preserve the failing fixture.

Review the correction, verify regression behavior, and publish a new immutable knowledge snapshot. Episode 2 should consume that snapshot in a distinct transfer task. Record which knowledge was reused and whether the result satisfies its frozen validation plan.

This demonstrates the intended closure only if the integrated runtime and evidence chain are actually executed. The existing example is a bounded fixture, not proof that G2 has been reached. Human review is allowed and must be disclosed.

## 10. From method paths to candidate operators

A relay should preserve useful discovery paths where available: the source method, alternative candidates, constraint relaxations, rejected branches, discriminating probes and validation decisions.

Recurring patterns may motivate a candidate CCC, MDT, perspective or transfer operator. Record its inputs, preconditions, transformation, outputs, resource costs, scope and failure modes. A candidate is not qualified merely because it summarizes several successful episodes.

For growth qualification, compare A (original library), B (expanded library without the candidate operator), and C (the same expanded library with the operator), under matched tasks and budgets. The C–B contrast is the primary test of the operator's incremental contribution. Preserve held-out task families and distinguish human-authored, AI-assisted and autonomous operator origins.

## 11. Review, integration and rollback

Suggested relay workflow labels are `PROPOSED`, `IN_REVIEW`, `ACCEPTED`, `INTEGRATED`, `DEFERRED` and `SUPERSEDED`. These are local contribution-management labels, not replacements for the residual or validation states in SPEC-005 and SPEC-006.

Review checks scope, reproducibility, contract compatibility, evidence strength, safety and provenance. Integration requires an explicit decision, affected revisions, regression evidence and a rollback reference. Changes to canonical identity, operation contracts or validation semantics require a corresponding specification revision and migration analysis.

Preserve old snapshots and evidence. Do not overwrite a counterexample to make a new implementation appear correct. A failed review should retain the useful findings and explain the remaining blocker. Update [CHANGELOG](../CHANGELOG.md) when a structural change is integrated.

## 12. Collective Learning and contribution routes

Researchers may contribute theory, conformance fixtures, independent replications, negative results, domain plugins, comparative baselines, documentation or illustration corrections. See [FUTURE-DIRECTIONS](../FUTURE-DIRECTIONS.md) and [BASELINES-AND-RELATED-WORK](../research/BASELINES-AND-RELATED-WORK.md).

Use repository issues or pull requests once the repository is publicly available and contribution channels are enabled. Identify the intended relay and link the relevant evidence. Disclose AI assistance, human review and external dependencies. Do not submit confidential data or unauthorized physical experiments. Confirm applicable licensing and attribution before integration.

The project uses a digital-first strategy, not a digital-only restriction. Embodied investigations require additional grounding, safety and authorization contracts; symbolic or simulated success is not physical validation.

## 13. Navigation and closing principle

Return to [README](../README.md), [START-HERE](../START-HERE.md), [CONTENTS](../CONTENTS.md), or [GLOSSARY](../GLOSSARY.md) for the broader research architecture.

The goal of a relay is not to preserve the original architecture unchanged. It is to make the next investigation more informed, more precise and more capable of discovering its own limitations.

> Preserve the method. Preserve the path. Preserve the evidence. Preserve the residual. Let the next relay determine what can grow.

IBMT seeks to investigate whether such evidence-governed accumulation can eventually improve method-learning ability itself. That remains a research hypothesis, not an established capability.
