# START HERE — IBMT

**Imitation-Based Method Transfer**  
*From Bio-Inspired Imitation to Hierarchical Method Transfer and Growing Method Intelligence*

Research Project No. 100 · v0.1.0 · Sizhe Tan & GPT-Obot

[Repository overview](README.md) · [Contents](CONTENTS.md) · [Glossary](GLOSSARY.md)

## 1. What is this project about?

IBMT investigates how a computational system might progress from imitation to controlled method transfer, and eventually improve its own ability to learn methods. Its starting point is modest: represent an existing method explicitly, relax selected equivalence constraints, generate a bounded set of proposals, and test them against an independent oracle.

The long-term objective is not simply a larger method library. It is to discover whether validated transfer episodes and recurring residuals can be converted into reusable structural operators that improve subsequent method discovery under comparable resource constraints.

This is a specification-first research program, not a finished autonomous learning system. The initial target is a reproducible digital method-learning loop. Physical-world grounding and autonomous operator growth remain separate research obligations.

## 2. The five-minute orientation

1. A method is represented as `M = (S, A, O, B)`: a subject, initial state, operation and resulting state.
2. A method cluster organizes related methods through four role-specific differential trees.
3. The initial kernel keeps the operation contract fixed and permits SAME, SIBLING or DESCENDANT relations from source to target in the other three roles.
4. Structural relations and joint constraints determine admission to the proposal set, not correctness.
5. Execution and independent validation produce scoped evidence, counterexamples and unresolved obligations.
6. Reviewed, versioned relay makes the resulting knowledge available to a subsequent episode.
7. Repeated residuals may motivate candidate perspectives, CCC/MDT structures and transfer operators. Their contribution must be qualified separately.

The architecture is intentionally incremental. Neither an LLM nor a distributed organizational plane is required for the first pure-SI loop.

## 3. Choose a reading route

| Reader | Start with | Continue with |
|---|---|---|
| Curious reader | [IBMT-001](papers/IBMT-001-Grand-Architecture-and-Research-Thesis.md) | [IBMT-002](papers/IBMT-002-From-Imitation-to-Method-Transfer.md), [IBMT-009](papers/IBMT-009-Digital-First-Method-Learning-Hypothesis.md) |
| Software engineer | [EX-002](examples/EX-002-Binary-Search-Method-Transfer-Lab.md) | [SPEC-001](specs/SPEC-001-Subject-SOS-Method-Schema.md), [SPEC-002](specs/SPEC-002-Method-Cluster-and-Differential-Tree-Schema.md), [SPEC-003](specs/SPEC-003-Hierarchical-Transfer-Kernel.md) |
| AI/LLM researcher | [IBMT-006](papers/IBMT-006-Heterogeneous-SI-LLM-Dual-Plane-Method-Transfer.md) | [SPEC-004](specs/SPEC-004-SI-LLM-Dual-Plane-and-Candidate-Fusion.md), [EX-006](examples/EX-006-SI-LLM-Dual-Plane-Comparative-Lab.md) |
| Method-learning researcher | [IBMT-007](papers/IBMT-007-Growing-Transfer-Intelligence-CCC-and-MDT.md) | [IBMT-010](papers/IBMT-010-From-Method-Transfer-to-Growing-Method-Intelligence.md), [SPEC-006](specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md) |
| Formal reasoning researcher | [EX-004](examples/EX-004-Formal-Reasoning-and-Proof-Method-Transfer-Lab.md) | [SPEC-005](specs/SPEC-005-Execution-Validation-and-Evidence-Contract.md) |
| Robotics researcher | [EX-005](examples/EX-005-Robotic-Grasping-and-Action-Transfer.md) | [IBMT-008](papers/IBMT-008-Method-Learning-Closure-and-Domain-Boundaries.md), [EXT-005](extensions/EXT-005-From-Digital-Method-Learning-to-Embodied-Intelligence.md) |
| Scientific reviewer | [Claims and evidence](research/CLAIMS-AND-EVIDENCE.md) | [Baselines](research/BASELINES-AND-RELATED-WORK.md), [Hypotheses](research/TESTABLE-HYPOTHESES.md), [Claims registry](research/STRUCTURAL-CLAIMS-REGISTRY.md) |
| Contributor | [MVP roadmap](research/MVP-VALIDATION-ROADMAP.md) | [Open residuals and relay](research/OPEN-RESIDUALS-AND-RELAY.md), [Relay invitation](RELAY-INVITATION.md) |

## 4. Bottom-up: start with a concrete transfer

Consider a binary-search method that finds the first occurrence of a target in a sorted integer sequence. Can its applicability be extended to finite floats, strings or timestamps?

The fixed operation is `FindFirstEqual@1`: return the smallest matching index under the declared comparator equivalence, or -1 if no match exists. An arbitrary matching index is not sufficient. The source and target must preserve this operation contract, including the duplicate policy.

The method representation is a reference to four semantic roles, not a four-field program listing. The subject denotes the acting computational entity or capability; the initial and resulting states describe the relevant before and after conditions. Implementation variants and contracts are tracked separately.

For a source `(S1,A1,O,B1)` and target `(S2,A2,O,B2)`, the MVP requires the three directional relations and the joint compatibility gate to pass. All three SAME relations constitute exact imitation; at least one permitted change constitutes a nontrivial hierarchical transfer path. Missing bindings are not wildcards.

In the bounded EX-002 fixture, 100 raw combinations pass the authored structural projection; four pass the joint gate, including one imitation and three nontrivial transfers. These counts are fixture observations, not integrated tree-kernel measurements. A duplicate-element counterexample distinguishes first-match behavior from arbitrary-match behavior.

**Try this:** read EX-002, copy its self-contained Python example into a local file, and run it in a clean Python environment. Inspect the independent linear oracle, the invalid-input checks and the mutant. Record the environment and actual output. Do not change float equality to epsilon tolerance without defining and validating a different contract.

Then ask whether the same result could be obtained simply by reusing a generic comparator-based binary search. If so, record that baseline rather than claiming a new learned algorithm.

## 5. Understand the admission boundary

The kernel works with pinned registry, method, organization, evidence and task-context snapshots. It resolves the fixed operation and the role-specific tree witnesses. The three relation checks and the joint compatibility gate use PASS, FAIL and UNRESOLVED semantics. A known failure blocks admission; an unresolved condition is not a negative fact and cannot be silently promoted.

A formal transfer proposal is still a proposal. Independent execution and validation are necessary to establish a scoped method claim. Budget truncation does not establish that no other candidate exists.

Read [IBMT-005](papers/IBMT-005-Hierarchical-Method-Transfer-MVP-Algorithm.md) and SPEC-003 for the precise algorithm, and SPEC-005 for the evidence contract. In a conflict, the versioned normative specifications govern the MVP rather than an illustrative figure or informal summary.

## 6. Build the smallest complete loop

```text
Pinned task and method knowledge
    -> bounded hierarchical proposals
    -> joint-constraint admission
    -> domain execution
    -> independent validation
    -> residual localization
    -> reviewed versioned update
    -> next method-learning episode
```

The first engineering milestone is two linked digital episodes with reproducible evidence, preserved failures and a traceable update. The second episode must actually consume the revised knowledge snapshot. A manually reviewed update is acceptable for this milestone if its origin is disclosed; it is not evidence of autonomous learning.

The [MVP validation roadmap](research/MVP-VALIDATION-ROADMAP.md) defines six phases:

| Phase | Goal | Gate |
|---|---|---|
| 0 | Structural conformance | G0 |
| 1 | Pure SI transfer | G1 |
| 2 | Reproducible digital closure | G2 |
| 3 | Controlled SI–LLM comparison | G3 |
| 4 | Operator qualification and growth | G4 |
| 5 | Domain extensibility | G5 |

Stop at G2 for the first complete MVP. Later phases are not prerequisites. The implementation directory is intended as an entry point for future code, not a claim that the runtime exists.

## 7. Add heterogeneous intelligence deliberately

The SI plane generates candidates using explicit organization and fixed-operation rules. The independent LLM plane receives the same task and operation contract but must not see the SI candidate set before its own generation is frozen. A separate LLM contextual evaluator may assess difficult compatibility questions; its exposure and role must be recorded.

Fusion preserves provenance and distinct implementation variants. A shared candidate is not independent proof, and an LLM-only candidate need not satisfy the SI hierarchy to enter the hybrid route, but must satisfy the common task and contract admission requirements. Neither generator substitutes for the independent oracle.

EX-006 is a synthetic replay of comparative queues, not a live SI–LLM experiment. Read SPEC-004 before implementing the A–F comparison. Measure both equal downstream validation opportunities and equal end-to-end resource budgets.

## 8. What would count as growing intelligence?

A validated episode may reveal a recurring residual. Researchers can localize it, propose a structural abstraction or transfer operator, and qualify the proposal using regression and held-out tasks. CCC and MDT are candidate structural resources in this research path, not automatically established causal explanations.

Compare three conditions on fresh tasks:

- A: original method library;
- B: expanded method library without the new operator;
- C: the same expanded library with the qualified operator.

B versus A estimates the contribution of additional method knowledge. C versus B isolates the incremental contribution of the operator under the stated experimental controls. Positive results in one fixture do not establish general or autonomous growth.

See H-007 and H-009 in [Testable hypotheses](research/TESTABLE-HYPOTHESES.md) and the qualification contract in SPEC-006.

## 9. Digital-first, not digital-only

The research hypothesis is that local breakthroughs in method learning may occur within controllable, executable and verifiable digital environments without requiring comprehensive understanding of the physical world.

Begin with algorithmic search, identity-based data transformations and finite formal reasoning. Domain plugins supply task contracts, implementation adapters, execution environments, independent oracles and evidence. Robotics requires additional grounding, sensing, physical compatibility and safety obligations. Symbolic success or simulation does not authorize physical execution.

Read IBMT-008 and IBMT-009 for the domain boundary and research strategy.

## 10. Evidence before claims

The repository distinguishes definitions, conditional propositions, bounded fixture observations, empirical hypotheses and long-term vision. E1 denotes specification or derivation evidence; E2 denotes executable fixture evidence. Integrated conformance, controlled held-out results and independent replication require additional work (E3–E5).

The current research package contains specifications and bounded examples, not a completed integrated runtime or demonstrated superiority over existing methods. The literature map is preliminary, not a systematic review. See the claims registry for scope and counterexample conditions.

Architecture illustrations are explanatory aids. Some draft figures require correction of Subject-SOS roles, tree labels, operation examples, specification references or roadmap labels before release. Use the textual specifications as the authority; do not interpret illustrative performance arrows as measured results.

## 11. Join the research relay

Start with an addressable residual rather than an unrestricted expansion. OR-001–OR-006 and proposed RP-001/RP-002 are the first implementation priorities. A useful contribution identifies its source snapshot, target residual, assumptions, reproducible procedure, independent evidence, negative results, proposed delta and regression or rollback obligations.

A counterexample, a stronger baseline or a simpler implementation can be as valuable as a successful transfer. Preserve unresolved observations explicitly. See [Open questions](research/OPEN-QUESTIONS.md) and [Open residuals and relay](research/OPEN-RESIDUALS-AND-RELAY.md).

## 12. Where to go next

For the fastest practical route, start with [EX-002](examples/EX-002-Binary-Search-Method-Transfer-Lab.md), then SPEC-001–003 and SPEC-005, followed by SPEC-006 and the MVP roadmap. For the research thesis, read IBMT-001, IBMT-009 and IBMT-010. For the full inventory, use [CONTENTS.md](CONTENTS.md).

> Start with imitation. Relax constraints deliberately. Validate every transfer. Preserve the residual. Qualify the next operator.

Release status: v0.1.0 research package in preparation. No DOI or formal release date is asserted here.
