# IBMT — Open Questions

**Imitation-Based Method Transfer**  
**Research Project No. 100 | v0.1.0 | 2026-11-26 (research initiation)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Research agenda; non-normative; Apache-2.0

## 1. Purpose and reading contract

IBMT investigates whether imitation, controlled relaxation of equivalence constraints, independent validation, and structural relay can support growing method intelligence. This document records what remains unknown rather than treating the proposed architecture as an accomplished capability.

Read alongside [Claims and Evidence](CLAIMS-AND-EVIDENCE.md) and [Testable Hypotheses](TESTABLE-HYPOTHESES.md). Those documents distinguish claims from evidence and specify experimental tests. This register identifies unresolved design choices and research questions. The planned [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md) will track concrete residual instances and handoffs; a question is not itself an observed residual.

The initial scope remains fixed-operation, bounded, digital-first transfer. Extensions are optional research branches, not prerequisites for implementing the six core specifications.

## 2. Question governance

Each question has a stable OQ identifier, a priority, a hypothesis connection, and a suggested discriminating investigation. Priorities are proposed engineering choices:

- **P0:** resolve sufficiently for a minimal executable closure; use existing specification decisions as defaults.
- **P1:** investigate after baseline closure, before making comparative capability claims.
- **P2:** advanced or cross-domain relay; do not block the MVP.

All questions below are OPEN at the research-agenda level. A specified convention can be settled for v0.1.0 while its empirical adequacy remains open. A question may later be LOCALIZED, UNDER_TEST, ANSWERED_WITHIN_SCOPE, DEFERRED, or SUPERSEDED. Closure requires a versioned answer, evidence references, scope, and remaining uncertainty. Negative results are legitimate answers.

## 3. Imitation and method identity

### OQ-001 — What is the unit of a method? [P0; H-001, H-002]

A Subject-SOS tuple describes a scoped semantic method, but different implementations can satisfy the same contract. Conversely, apparently identical implementations can serve different tasks. Is the current canonical tuple sufficient to distinguish methods at the intended granularity?

**Investigation:** construct pairs with identical tuples and different implementation variants, and pairs with identical code but different output obligations. Test canonicalization, provenance preservation, and semantic versus variant counts. Retain the SPEC-001 identity convention until counterexamples justify a versioned change. Do not equate an unstored tuple with a scientifically novel algorithm.

### OQ-002 — How far can imitation be relaxed? [P1; H-001, H-002]

Exact imitation is a special case by definition. It remains unknown whether successive relaxation of subject and state constraints provides a useful search order. Relaxing one field can be more consequential than relaxing three others.

**Investigation:** compare exact imitation, one-field substitution, and bounded multi-field substitution under matched budgets. Stratify by semantic distance and joint constraints. Measure valid yield and invalid admissions rather than assuming monotonic improvement with relaxation.

### OQ-003 — What should partial method descriptions contribute? [P0; H-001]

Unknown, unspecified, and unconstrained bindings are different. Partial records may support discovery but cannot automatically become executable methods.

**Investigation:** use missing subject, missing state, and explicit unconstrained examples to test resolution and completion obligations. Preserve unresolved drafts separately; require complete canonical references before fixed-operation kernel admission.

## 4. Differential trees and method clusters

### OQ-004 — Which perspective makes a hierarchy method-relevant? [P1; H-003]

A taxonomic sibling relation may be irrelevant to execution. A timestamp and an integer can share an ordering capability without sharing all semantics.

**Investigation:** compare a generic taxonomy, a capability-oriented hierarchy, and bounded enumeration using identical source records and task families. Freeze tree construction effort and account for maintenance costs. Use held-out comparator and representation cases.

### OQ-005 — How should directional relations be interpreted? [P0; H-001, H-003]

Same, sibling, and descendant are retrieval/admission relations under a declared perspective, not universal equivalence. A descendant may impose stronger preconditions or weaker guarantees.

**Investigation:** test immediate siblings, reverse ancestry, missing mappings, out-of-scope edges, and multi-edge witnesses. Keep SPEC-002 directional semantics fixed in the MVP. Record contract failures separately from structural relation failures.

### OQ-006 — How should method clusters split or merge? [P2; H-003, H-007]

Common ancestry may not be enough to justify a cluster when its members have incompatible contracts or divergent reuse patterns. Excessive splitting may destroy useful discovery paths.

**Investigation:** compare versioned split/merge proposals against the unchanged cluster on held-out tasks, with equal library content. Measure retrieval work, valid yield, and regression losses. Preserve historical references and rollback capability.

## 5. Joint constraints and the kernel

### OQ-007 — What cannot be captured by independent trees? [P0; H-002]

Three individually admissible substitutions may be jointly incompatible. The binary-search fixture illustrates ordering, comparator, capability, and result-policy coupling.

**Investigation:** construct positive and negative joint tuples with identical per-field relation statuses. Test PASS/FAIL/UNRESOLVED precedence and independent oracle outcomes. A known failure dominates an unresolved condition; uncertainty must not become a pass.

### OQ-008 — How should bounded search preserve meaning? [P0; H-002, H-003]

Pruning and indexing can reduce work but may silently omit admissible candidates or erase unresolved diagnostics.

**Investigation:** compare optimized retrieval with the finite Cartesian reference in SPEC-003. Verify exhaustive candidate equality when complete, deterministic prefixes where promised, witness integrity, and honest truncation reporting. Budget exhaustion is not evidence of absence.

### OQ-009 — When should Operation itself become transferable? [P2; H-007]

Operation similarity is not contract compatibility. First-match and last-match search can agree on some inputs while disagreeing on duplicates.

**Investigation:** use the separate opt-in route in [EXT-001](../extensions/EXT-001-Beyond-Fixed-Operation-Transfer.md). Compare contract refinement, adapters, and bounded composition with independent target oracles. Never silently relax the fixed-operation kernel.

## 6. SI–LLM heterogeneous intelligence

### OQ-010 — Are independent generators genuinely complementary? [P1; H-004]

Different mechanisms do not guarantee independent errors or unique useful discoveries. The synthetic replay in EX-006 demonstrates fusion mechanics, not live complementarity.

**Investigation:** run SI and LLM independently on frozen tasks, with exposure logs and common task contracts. Measure unique validated semantic keys and variants, overlap, shared failures, and total generation cost. Include repeated LLM runs and a bounded substitution baseline.

### OQ-011 — When does fusion justify its cost? [P1; H-005]

A larger candidate union may produce no additional validated methods under a tight budget. Queue ordering and expensive generation can reverse apparent advantages.

**Investigation:** compare exact imitation, SI, LLM, SI with contextual evaluator, independent fusion, and bounded substitution. Use matched total-resource envelopes and report generation and validation costs separately. Evaluate budget-response curves rather than one favorable operating point.

### OQ-012 — How should contextual judgment become testable? [P1; H-004, H-006]

An LLM can suggest missing constraints without providing a reliable proof of their truth. Its explanation may also be post-hoc.

**Investigation:** require structured claims, scope, proposed probes, and provenance. Test whether suggestions localize actual failures more effectively than deterministic probes or no evaluator. Keep independent generation and exposed evaluation roles distinct.

## 7. Perspective lifecycle and organizational planes

### OQ-013 — When should a perspective become persistent? [P1; H-006]

Repeated use alone does not establish reuse value. Correlated evidence, changing tasks, and maintenance costs can make materialization counterproductive.

**Investigation:** compare persistent-only, overbuilt, on-demand, and evidence-driven lifecycle strategies. Require independent qualification, cost accounting, and held-out utility before promotion. See [EXT-002](../extensions/EXT-002-Perspective-Lifecycle-and-On-Demand-LLM.md).

### OQ-014 — Which mountain should be called? [P2; H-003, H-006]

Mountain-Echo discovery introduces a second organizational dimension, but a call strategy must choose plane, group, granularity, and budget. The same perspective need not have equal value for different tasks.

**Investigation:** compare individual calls, group calls, and merged calls on the same native method library. Measure unique valid discoveries, duplicate responses, communication work, and missed candidates. Preserve native identity and couple plane algorithms through response aggregation rather than assuming a common internal algorithm.

### OQ-015 — When is a new organizational plane justified? [P2; H-006, H-007]

A new plane may expose useful relations or merely duplicate existing indexes. More planes do not necessarily mean more intelligence.

**Investigation:** compare native-only, native plus second plane, and multi-plane retrieval with identical records and budgets. Ablate each plane; measure marginal valid yield and maintenance burden. See [EXT-003](../extensions/EXT-003-Multi-Plane-Organizational-Method-Transfer.md).

## 8. Evidence, decision depth and falsification

### OQ-016 — What constitutes sufficient validation? [P0; H-008]

Finite tests establish only scoped evidence. A passing implementation may fail outside the tested domain; an oracle can itself be defective.

**Investigation:** freeze validation plans, use independent oracles, boundary cases, deliberate mutants, and explicit invalid-input policies. Distinguish VALIDATED, FALSIFIED, INCONCLUSIVE, and NOT_TESTED under SPEC-005. Do not treat fixture execution as integrated conformance.

### OQ-017 — Can residual localization identify causes? [P1; H-007]

A failure location is not necessarily its causal origin. Several coupled constraints can explain the same observation.

**Investigation:** use controlled interventions, minimal counterexamples, alternative explanations, and regression checks. Retain competing residual hypotheses until discriminating evidence is available. Follow SPEC-006 versioning and approval rules.

### OQ-018 — How deep should investigation proceed? [P2; H-005, H-009]

A low-confidence candidate may have high discovery value. Shared probes may unlock multiple methods, but may also waste scarce resources.

**Investigation:** compare fixed order, greedy value/cost, exploration quotas, and dependency-aware bounded lookahead. Include unsuccessful and unresolved probes. Calibrate confidence separately from action priority. See [EXT-004](../extensions/EXT-004-Method-Transfer-Scoring-and-Decision-Depth.md).

## 9. Growing method intelligence

### OQ-019 — How does an episode become an operator? [P1; H-007]

A recurring transformation may be a reusable method-learning operator or a manually encoded special case. Frequency is insufficient to distinguish them.

**Investigation:** derive candidate operators from development episodes, freeze their preconditions and transformations, and qualify them on separate task families. Compare generic template reuse and manual rules. Record human contribution explicitly; do not label human-authored operators autonomous learning.

### OQ-020 — How do CCC and MDT structures emerge? [P2; H-007, H-009]

Repeated joint residuals may motivate CCC or MDT structures, but the minimal useful representation and discovery procedure remain open.

**Investigation:** compare explicit joint predicates with proposed multi-dimensional structures using the same evidence and method library. Test whether the new structure improves localization or proposal generation enough to justify construction and maintenance. Avoid claiming automatic CCC/MDT evolution before implementation.

### OQ-021 — Does the ability to learn methods actually grow? [P1; H-009]

This is the central empirical question. More stored methods can improve task performance without improving the ability to discover methods.

**Investigation:** compare A (original library), B (expanded library), and C (the same expanded library plus qualified operators). Freeze semantic identity, held-out tasks, and comparable resource budgets. C minus B estimates the incremental operator contribution under those conditions. Repeat with fresh task families and multiple learning rounds to investigate sustained growth. A single positive comparison does not establish open-ended intelligence evolution.

### OQ-022 — Can the system learn its own discovery strategy? [P2; H-009]

Retrieval, call selection, probing, and validation scheduling are themselves methods. Learning them introduces feedback loops and possible overfitting to previous tasks.

**Investigation:** qualify learned decision policies against frozen policies on unseen task families, including distribution shifts and resource constraints. Preserve a safe baseline and rollback path. Separate policy learning from method-library expansion.

## 10. Digital-first closure and domain boundaries

### OQ-023 — What is the smallest credible digital closure? [P0; H-008]

A successful candidate execution alone is not a learning loop. A minimal closure should include discovery, admission, execution, independent validation, residual recording, and a versioned update or explicit no-update decision.

**Investigation:** integrate one binary-search task family, including a deliberate failure and a new target task. Log all stages and replay from pinned snapshots. Require no LLM or automatic operator discovery for this first milestone.

### OQ-024 — How much of the kernel is domain-independent? [P1; H-010]

Subject-SOS and evidence interfaces may generalize while execution and compatibility remain domain-specific. A universal interface is not proof of a universal method-learning algorithm.

**Investigation:** reuse the frozen kernel across binary search, stable deduplication, and finite Horn reasoning with explicit plugins. Measure changes to core code, plugin effort, valid yield, and unresolved cases. Compare direct domain-specific solutions.

### OQ-025 — Does digital-first provide a practical advantage? [P1; H-008]

Controllable digital tasks may enable faster iteration, but benchmark simplicity and strong oracles can bias comparisons. The hypothesis is local feasibility, not digital superiority over all physical learning.

**Investigation:** document time, cost, closure completeness, and oracle availability for selected task families. Report task complexity and selection bias. Treat broader comparative advantage as a separate hypothesis requiring matched tasks.

### OQ-026 — What must be learned anew in embodied domains? [P2; H-010]

Symbolic transfer cannot establish physical grounding, dynamics, sensing reliability, or safety. A simulated pass is not physical authorization.

**Investigation:** follow the staged route in [EXT-005](../extensions/EXT-005-From-Digital-Method-Learning-to-Embodied-Intelligence.md), beginning with symbolic models. Require independent domain evidence and authorized review before physical trials. Compare transferable architecture with substrate-specific assumptions.

## 11. Collective learning and scientific governance

### OQ-027 — How can another researcher reproduce a transfer episode? [P0; H-008]

A narrative alone is insufficient for replay. References, task contracts, budgets, oracle versions, and negative outcomes must survive handoff.

**Investigation:** package a minimal episode with immutable snapshots and executable fixture; ask a separate contributor to reproduce it without undocumented context. Record missing dependencies and ambiguous instructions.

### OQ-028 — How should prior art delimit IBMT claims? [P1; H-002, H-007, H-009]

Analogy, case-based reasoning, imitation learning, program synthesis, transfer learning, and meta-learning offer relevant precedents. Similar terminology neither establishes equivalence nor novelty.

**Investigation:** conduct a systematic related-work review and compare mechanisms, assumptions, and empirical baselines. The planned [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md) should distinguish conceptual comparisons from measured ones. Avoid priority claims until supported.

## 12. Dependency and priority map

| Work package | Questions | Exit condition |
|---|---|---|
| Identity and conformance | 001, 003, 005, 007, 008 | Complete finite reference behavior and diagnostics |
| Digital closure | 016, 023, 027 | Reproducible end-to-end episode including failure |
| Pure SI discovery | 002, 004 | Controlled discovery comparisons |
| Hybrid intelligence | 010–012 | Live, exposure-controlled comparisons |
| Growth and lifecycle | 013, 017, 019, 021 | Qualified operators and held-out ablation |
| Domain extension and review | 024, 025, 028 | Plugin comparison and bounded claims |
| Advanced relay | 006, 009, 014, 015, 018, 020, 022, 026 | Separate extension-specific qualification |

P0 is deliberately narrow. It does not require distributed Mountain-Echo search, live LLM integration, automatic tree construction, operation transfer, scoring optimization, or physical robotics.

## 13. Proposed first investigation

Start with EX-002 and the fixed operation `FindFirstEqual@1`. Freeze a small source library, four role trees, target domains, joint constraints, and an independent linear oracle. Include duplicates, empty inputs, unsorted inputs, and incompatible comparator assumptions. Execute the reference kernel, retain all witnesses, test admitted variants, record a falsified mutant, and produce a versioned residual update. Then replay on a separate target profile.

This is a proposed integration exercise, not a report of completed runtime work. Its purpose is to resolve practical P0 questions before expanding the architecture. Existing fixture results remain scoped to their original experiments.

## 14. Relay protocol

A contributor may select one OQ and submit a bounded relay package containing:

```yaml
question_id: OQ-021
status: OPEN
hypothesis_refs: [H-009]
scope: finite_digital_task_family
baseline_snapshot: null
proposed_intervention: qualified_operator_ablation
evidence_refs: []
negative_results: []
remaining_uncertainty: not_yet_tested
next_action: freeze_task_split_and_resource_budget
```

This illustrative manifest is not a normative schema. A relay should include the question, proposed answer, alternative explanations, executable evidence where applicable, costs, limitations, and remaining questions. Use independent `relay/RP-xxx-*` modules when a contribution warrants a substantial research package. Do not overwrite historical evidence or silently modify core contracts.

## 15. Closing research principle

The purpose of an open-question register is not to maximize the number of research branches. It is to preserve important uncertainty while allowing a small executable core to move forward.

IBMT begins with imitation and constrained transfer. Its longer-term ambition is to learn the structures and strategies through which methods are discovered, validated, and transferred. Whether this ambition can be realized is an empirical question, not a consequence of architectural completeness.

**Resolve the minimum needed for closure; preserve the residuals needed for growth; qualify every expansion against evidence.**

## 16. Related repository documents

- [Grand architecture](../papers/IBMT-001-Grand-Architecture-and-Research-Thesis.md)
- [Hierarchical transfer algorithm](../papers/IBMT-005-Hierarchical-Method-Transfer-MVP-Algorithm.md)
- [Growing transfer intelligence](../papers/IBMT-007-Growing-Transfer-Intelligence-CCC-and-MDT.md)
- [Digital-first hypothesis](../papers/IBMT-009-Digital-First-Method-Learning-Hypothesis.md)
- [Kernel specification](../specs/SPEC-003-Hierarchical-Transfer-Kernel.md)
- [Evidence contract](../specs/SPEC-005-Execution-Validation-and-Evidence-Contract.md)
- [Residual and relay specification](../specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md)
- [Binary search lab](../examples/EX-002-Binary-Search-Method-Transfer-Lab.md)
- [MVP validation roadmap (planned)](MVP-VALIDATION-ROADMAP.md)
