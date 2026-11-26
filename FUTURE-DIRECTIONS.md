# Future Directions

**IBMT — Imitation-Based Method Transfer**  
*From Bio-Inspired Imitation to Hierarchical Method Transfer and Growing Method Intelligence*  
Research Project No. 100 · v0.1.0 · Sizhe Tan & GPT-Obot

## 1. Purpose and research posture

IBMT begins with a deliberately restricted model of imitation and hierarchical method transfer. Its long-term ambition is to investigate whether validated transfer experience can become a resource for improving the ability to learn methods itself. This document describes possible research directions, not a commitment to implement every proposed structure or a report of achieved capabilities.

The first priority remains the reproducible digital closure defined in the [MVP roadmap](research/MVP-VALIDATION-ROADMAP.md). Future work should be selected by observed residuals, expected research value, and available resources. A richer architecture is justified only when it addresses a demonstrated limitation or a clearly formulated experimental question.

The central strategic hypothesis is **Digital-First, Not Digital-Only**: local breakthroughs in method learning may be possible within controllable, executable and verifiable digital environments without first solving comprehensive physical-world understanding. Cross-domain and embodied generalization remain separate research obligations.

## 2. FD-001 — Beyond fixed-operation transfer

The current kernel represents a method as M = (S, A, O, B), with a constrained operation O. For complete resolved methods, the MVP admits directional SAME, SIBLING or DESCENDANT relations in the subject and two state projections, subject to the fixed operation contract and joint compatibility checks. Exact imitation is the all-SAME special case within the same admission context.

The next question is whether operation contracts can themselves be transformed through explicit, testable relations. Similar operation names or nearby tree positions are insufficient. A transformation must expose changed preconditions, postconditions, invariants and obligations.

A staged experiment should begin with first-match versus last-match search, where duplicate elements distinguish the contracts. Later stages can examine adapters and composition, including compatibility of intermediate states. The baseline should include ordinary parameterization and manually authored adapters.

**Exit evidence:** contract-specific positive and negative tests, explicit authorization of operation changes, and preservation of the original fixed-operation kernel as a regression baseline.

**References:** [EXT-001](extensions/EXT-001-Beyond-Fixed-Operation-Transfer.md), OR-016, RP-009.

## 3. FD-002 — Generative method grammar and method paths

Method learning may progress from transferring an existing tuple to generating a new method path. A constrained grammar could explore method plus delta, composition of two methods plus delta, and transformation into a method variant. These are research operators rather than unrestricted permission to generate arbitrary programs.

A useful representation should preserve not only the final method but also the derivation path: source methods, transformation decisions, rejected alternatives, assumptions and verification obligations. Different paths leading to the same canonical method may retain different explanatory or reuse value.

Start with a small typed grammar for digital search and identity-projection tasks. Compare it against grammar-guided synthesis, generic reuse and case adaptation under matched budgets. Measure valid semantic discoveries separately from implementation variants and derivation paths. Do not count syntactic novelty as method novelty.

**Exit evidence:** reproducible generation traces, independently validated compositions, and a controlled comparison demonstrating where the grammar helps or fails.

**References:** [IBMT-010](papers/IBMT-010-From-Method-Transfer-to-Growing-Method-Intelligence.md), [Related work](research/BASELINES-AND-RELATED-WORK.md), OR-016.

## 4. FD-003 — Learning method-relevant differential trees

The four initial differential trees are projections of Subject, State A, Operation and State B. They are manually constructed, perspective-scoped organizational structures, not replacements for canonical method records. Their relations are directional and do not establish unrestricted equivalence.

A future system could propose alternative organizations from transfer successes, counterexamples and recurring compatibility obligations. The question is not whether it can create a taxonomy, but whether that taxonomy helps discover valid methods under realistic costs.

Compare a method-relevant tree with a general-purpose taxonomy, a degree/depth-matched random organization and native enumeration. Freeze the method library and task split. Record construction and maintenance cost as well as query cost, coverage and validated yield. A tree that simply memorizes qualification tasks should not be promoted.

**Exit evidence:** held-out improvement under a declared resource budget, traceable edge assertions, scope checks and immutable snapshot revisions.

**References:** [SPEC-002](specs/SPEC-002-Method-Cluster-and-Differential-Tree-Schema.md), H-003, OR-008, RP-003.

## 5. FD-004 — Perspective lifecycle and on-demand intelligence

Prebuilding every possible perspective would introduce substantial organizational and maintenance overhead. IBMT therefore distinguishes persistent, on-demand and emerging perspectives. A context-specific perspective may be valuable for a single task without deserving permanent storage.

Future work should study when to construct a perspective, how to evaluate its usefulness, and when to retain, revise or retire it. LLM assistance may be useful for multi-factor contextual interpretation, but its suggestions remain hypotheses until resolved and tested.

An emerging perspective should carry evidence of recurring demand, reusable discriminative value and bounded maintenance cost. Qualification should compare persistent-only, many-prebuilt, deterministic on-demand, LLM-assisted and evidence-driven growth configurations. Retirement should preserve historical references rather than erase the evidence trail.

**Exit evidence:** measured reuse on fresh tasks, explicit construction and maintenance costs, and no unacceptable degradation in valid discovery coverage.

**References:** [EXT-002](extensions/EXT-002-Perspective-Lifecycle-and-On-Demand-LLM.md), H-006, OR-011, RP-005.

## 6. FD-005 — Multi-plane organization and Mountain-Echo Search

Hierarchical trees are one organizational plane. Horizontal calling and echoing, contextual perspectives, joint-constraint indexes and evidence-relay structures may provide complementary access paths. The native plane remains the owner of canonical method records; organization planes refer to them rather than silently duplicating or redefining them.

The Mountain-Echo Search research direction raises a concrete planning problem: which mountain should be called, at what granularity, and whether calls should be individual or grouped? A missing echo must not be interpreted as a negative result when coverage is incomplete. Cross-plane evidence must retain its provenance and distinguish repeated reports from independent support.

Begin with deterministic local indexes, then compare native enumeration, hierarchical retrieval and additional horizontal retrieval under equal budgets. Distributed implementations should follow only if local experiments expose a meaningful scaling bottleneck.

**Exit evidence:** auditable retrieval coverage, stable canonical identity, correct handling of stale references and truncation, and measured benefit beyond a simple union of indexes.

**References:** [EXT-003](extensions/EXT-003-Multi-Plane-Organizational-Method-Transfer.md), OR-017, RP-005.

## 7. FD-006 — Heterogeneous SI–LLM method intelligence

Pure SI and independent LLM generation may provide complementary proposals. Independence here means controlled information exposure during generation; it does not imply statistically independent errors or independent evidence. An LLM contextual evaluator is a distinct role from an independent generator.

Future experiments should retain SI-only, shared and LLM-only discoveries, preserve source paths and implementation variants, and apply the same task contract and independent validation obligations. LLM-only candidates need not satisfy the SI hierarchy but must satisfy the common hybrid admission contract. Unresolved labels cannot silently become canonical entities.

The A–F comparisons in SPEC-004 should be executed with actual generators, rather than relying on the existing synthetic replay. Both equal-validation-budget and equal-end-to-end-budget comparisons are necessary. Model versions, prompts, exposure logs, token costs and human intervention should be recorded.

**Exit evidence:** unique validated discoveries in both directions where supported, controlled estimates of fusion benefit, and explicit reporting of adverse or inconclusive outcomes.

**References:** [SPEC-004](specs/SPEC-004-SI-LLM-Dual-Plane-and-Candidate-Fusion.md), [EX-006](examples/EX-006-SI-LLM-Dual-Plane-Comparative-Lab.md), H-004/H-005, OR-009/010, RP-004.

## 8. FD-007 — Adaptive scoring, decision depth and low-cost probing

Once a candidate space becomes large, the order of probing and validation may matter as much as candidate generation. Scoring is an optional scheduling mechanism, not a replacement for admission, independent validation or safety gates.

Research should compare fixed ordering, greedy ranking, exploration-aware policies and dependency-aware probing. A shared residual may be investigated once to inform several candidate variants, provided the probe's scope and evidence dependencies are explicit. Unknown confidence must not be silently converted into zero probability or a calibrated probability estimate.

A decision policy should be able to stop, defer or request additional evidence. Its performance should be assessed by valid discoveries, resource consumption, residual information gained and missed opportunities, rather than by a score alone.

**Exit evidence:** matched-budget experiments, transparent scheduling traces, preservation of hard gates and uncertainty, and regression tests for premature rejection.

**References:** [EXT-004](extensions/EXT-004-Method-Transfer-Scoring-and-Decision-Depth.md), OR-018, RP-009.

## 9. FD-008 — From recurring residuals to CCC, MDT and transfer operators

Validated episodes and falsified proposals can expose recurring joint constraints and differential dependencies. CCC and MDT are candidate structural resources for organizing these dependencies and transforming transfer experience into reusable operators. Their usefulness and automatic emergence remain research questions.

A candidate operator should declare its input types, preconditions, transformation, output obligations, resource bounds, evidence references and applicability scope. Localization of a residual does not by itself establish its cause. Competing explanations should be probed before promoting a structural change.

Start with identity-projection and first-match search examples. Compare manually authored rules, generic templates and residual-derived candidates. Keep discovery, qualification and held-out tasks separate. A qualified operator may be introduced through a reviewed snapshot update with regression evidence and rollback references.

**Exit evidence:** independently qualified operators that solve fresh transfer problems within their declared scope, with negative results retained and operator origin disclosed.

**References:** [SPEC-006](specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md), H-007, OR-012/019, RP-006.

## 10. FD-009 — Testing the growth of method-learning ability

The strongest long-term claim is not that the system stores more methods, but that it becomes better at learning methods. This requires an experimental separation of knowledge accumulation from operator contribution.

| Group | Configuration |
|---|---|
| A | Original method library |
| B | Expanded method library |
| C | Same expanded library plus qualified transfer operators |

B minus A estimates the contribution of additional method knowledge under the chosen experimental conditions. C minus B is the primary contrast for the incremental contribution of operators. Both comparisons require matched held-out tasks, comparable resources and controlled exposure. Include learned-library synthesis and other strong baselines where appropriate.

Repeated qualification on fresh task families is necessary before suggesting sustained growth. Report costs of operator discovery, qualification and maintenance, not only inference costs. A negative result may indicate an ineffective operator, an inappropriate perspective or a limit of the proposed growth mechanism.

**Exit evidence:** controlled held-out gains attributable to qualified operators, with uncertainty estimates and explicit limits on generalization.

**References:** [IBMT-007](papers/IBMT-007-Growing-Transfer-Intelligence-CCC-and-MDT.md), H-009, OR-013, RP-007.

## 11. FD-010 — Digital-first domain expansion

Digital computation, software engineering and finite formal reasoning offer useful environments because contracts and independent oracles can often be made explicit. This does not imply that all digital problems are easy or decidable.

Freeze the core kernel and test domain plugins for search, stable identity-based deduplication and finite Horn reasoning. A plugin should supply domain resolution, compatibility checks, execution and an independent validation interface without silently changing the semantics of the common kernel. A fresh domain should be selected before qualification, not after observing favorable outcomes.

Compare against direct domain-specific solutions and generic reuse. Record changes required in the core separately from plugin development costs. A plugin that requires rewriting the kernel may reveal a genuine boundary rather than a successful generalization.

**Exit evidence:** reproducible closure in additional digital domains, explicit plugin contracts and documented kernel limitations.

**References:** [IBMT-009](papers/IBMT-009-Digital-First-Method-Learning-Hypothesis.md), H-008/H-010, OR-014, RP-008.

## 12. FD-011 — Embodied grounding and physical-world transfer

Bio-inspired examples motivate IBMT but do not establish biological fidelity. A symbolic cat-jumping or robotic grasping model is not evidence of animal cognition, physical feasibility or safety.

Future embodied work should separate digital closure, grounding, symbolic checks, simulation, hardware-in-loop evaluation and authorized physical trials. Progression is conditional, not automatic. Domain-specific sensing, uncertainty, actuation, safety and authorization obligations must be satisfied independently.

The relevant question is which digital method-learning structures survive grounding and which require new constraints or representations. Physical trials require appropriate expert oversight and cannot be authorized by an IBMT admission or scoring result.

**Exit evidence:** scoped grounding contracts and independently assessed physical evidence, with simulation-to-reality limitations explicitly reported.

**References:** [EXT-005](extensions/EXT-005-From-Digital-Method-Learning-to-Embodied-Intelligence.md), OR-020, RP-008.

## 13. FD-012 — Collective learning and scientific self-correction

The research program itself can become a test environment for structural relay. Claims, evidence, residuals and proposed updates should be independently addressable. A relay should transmit the conditions of a result, not merely its conclusion.

Future contributors may supply negative experiments, alternative baselines, better oracles, revised trees or new operators. Each contribution should preserve provenance, resource accounting, scope and reproducibility instructions. Conflicting evidence should trigger localization and review, not automatic deletion or averaging.

The modular Relay Piece organization enables bounded contributions without requiring a contributor to understand the entire SI program. Cross-project integration with MET, DGML-IFL, Mountain-Echo Search and multi-plane organizational intelligence should be driven by explicit interface contracts and observed residuals.

**Exit evidence:** independently reproducible relay packages, reviewed structural deltas and traceable claim revisions.

**References:** [Structural claims registry](research/STRUCTURAL-CLAIMS-REGISTRY.md), [Open residuals and relay](research/OPEN-RESIDUALS-AND-RELAY.md), OR-015.

## 14. Research sequencing and resource allocation

| Horizon | Priority | Directions |
|---|---|---|
| First closure | G0–G2; mandatory | Conformance, pure SI, execution, evidence and two-episode relay |
| Comparative discovery | After closure | FD-003, FD-006, FD-010 |
| Structural growth | After suitable evidence | FD-004, FD-005, FD-008, FD-009 |
| Advanced generation | Conditional | FD-001, FD-002, FD-007 |
| Embodied extension | Separate qualification | FD-011 |
| Continuous governance | Throughout | FD-012 |

This is a suggested dependency-oriented allocation, not a calendar or release commitment. G3–G5 remain the roadmap's controlled comparison, operator qualification and domain extensibility gates. Limited exploratory work may proceed in parallel, but should not block G0–G2 or be represented as completed qualification.

Use the [open questions](research/OPEN-QUESTIONS.md) and residual registry to select the next experiment. Prefer a small probe that distinguishes competing explanations over a large implementation that makes attribution difficult. Reuse established methods wherever they already solve the problem.

## 15. Research acceptance and explicit leftovers

Every future direction should identify a task family, frozen source resources, baseline, budget, independent oracle, counterexample policy and promotion criteria before claiming improvement. Record incomplete runs and unknown outcomes separately from falsification. Preserve evidence at its actual level; executable fixtures do not establish integrated conformance or held-out superiority.

The current release does not claim an integrated runtime, autonomous tree learning, live SI–LLM complementarity, automatic CCC/MDT emergence, sustained intelligence growth or physical-world generalization. The FD identifiers in this document are navigation identifiers, not new normative specifications or replacements for existing H, OR or RP identifiers.

See [Claims and evidence](research/CLAIMS-AND-EVIDENCE.md), [Testable hypotheses](research/TESTABLE-HYPOTHESES.md) and the [MVP roadmap](research/MVP-VALIDATION-ROADMAP.md) for current evidence boundaries and acceptance obligations.

## 16. Closing research direction

Start with imitation. Relax constraints deliberately. Validate every transfer. Preserve the residual. Qualify the next operator.

The long-term objective is to investigate structural mechanisms through which the ability to discover, generate, validate and transfer methods can itself grow. The path toward that objective should remain incremental, falsifiable and open to collective learning.

[README](README.md) · [Start here](START-HERE.md) · [Contents](CONTENTS.md) · [Glossary](GLOSSARY.md)
