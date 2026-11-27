# IBMT-007 — Growing Transfer Intelligence: CCC and MDT

**Research program:** Imitation-Based Method Transfer (IBMT)  
**Subtitle:** From Validated Transfer Experiences to Reusable Method-Learning Operators  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Research initiation:** 2026-11-26  
**Research project:** No. 100  
**License:** Apache-2.0  
**Status:** Specification-first research proposal; empirical validation pending

## Abstract

Imitation-Based Method Transfer (IBMT) begins with a deliberately restricted method-transfer kernel: a fixed Operation and directional hierarchical relations over Subject, StateA, and StateB. This paper investigates what happens after repeated transfer attempts have been independently evaluated. Rather than treating each successful transfer as an isolated addition to a method library, IBMT proposes that recurrent transfer patterns, failure boundaries, and cross-dimensional dependencies may become reusable operators for subsequent method learning. CCC and MDT are investigated as complementary structural mechanisms for organizing these experiences and governing their reuse. The proposed architecture separates native method records, transfer episodes, organizational structures, executable operators, and validation evidence. It introduces a residual-driven lifecycle for discovering, testing, promoting, revising, and retiring operators, with explicit controls against circular validation and structural overgrowth. A digital-first experimental program tests whether accumulated transfer intelligence improves held-out method discovery under matched resource budgets. The central claim is a research hypothesis, not a demonstrated result: learning how to transfer methods may itself become an object of cumulative structural learning.

**Keywords:** method learning, imitation, hierarchical transfer, CCC, MDT, residual localization, structural relay, operator learning, digital biomimetics, structural intelligence

## 1. From learning methods to learning how to learn methods

A system that stores a newly discovered method has acquired knowledge. A system that can reuse the process through which that method was discovered may have acquired a more general capability.

Consider a sequence of successful transfers from a source method to several target contexts. The immediate result is a collection of methods. A potentially more important result is a recurring relationship between the changes in the source and target fields, the conditions under which those changes are admissible, and the validation procedures that establish their usefulness.

IBMT distinguishes three accumulation levels:

| Level | Accumulated asset | Potential benefit |
|---|---|---|
| L1 | Validated methods | Direct retrieval and reuse |
| L2 | Validated transfer experiences | Reuse of source-to-target adaptation patterns |
| L3 | Validated transfer operators | Reuse of procedures for generating and testing further adaptations |

L3 is not guaranteed by the existence of L1 or L2. The transition requires abstraction, localization, independent evaluation, and evidence that the abstraction generalizes beyond its construction examples.

The objective is therefore not simply a larger method repository. It is a repository whose accumulated experiences can improve its own method-learning procedures.

## 2. Architectural position

IBMT-005 defines the restricted transfer kernel. IBMT-006 adds heterogeneous SI–LLM proposal generation. This paper places a learning layer downstream of their validation interfaces, without changing the initial kernel's admission semantics.

![Perspective lifecycle and growing intelligence](../figures/Fig-007-Perspective-Lifecycle-and-Growing-Intelligence.png)

```mermaid
flowchart TD
    T[Transfer task] --> G[SI and optional LLM proposal generation]
    G --> V[Independent execution and validation]
    V --> E[Transfer episode ledger]
    E --> R[Residual localization and recurring patterns]
    R --> C[Candidate CCC and MDT structures]
    C --> O[Candidate transfer operators]
    O --> H[Held-out evaluation]
    H -->|Qualified| P[Versioned operator registry]
    H -->|Failed or inconclusive| R
    P --> G
```

The feedback path is controlled by validation gates. It is not permission for a proposal generator to certify its own output.

The initial implementation may use a simple append-only ledger and manually authored operators. Automated structure discovery is a later experiment, not a prerequisite for the first MVP.

## 3. Transfer episodes as the unit of learning

Let a method be represented by `M = (S, A, O, B)`, where the fields denote Subject, initial State, Operation, and resulting State. A transfer episode records an attempted adaptation from a source method to a target proposal.

Define an episode as:

`E = (task, source, target, delta, context, provenance, execution, evidence, verdict, residuals, versions)`.

The delta describes the changes in the fields and associated contracts. It is not assumed to be a numeric subtraction. A field replacement, a precondition refinement, and a change in a validation oracle are different delta types.

A useful episode contains the following:

- Source method identity and validation scope.
- Target bindings and operation contract version.
- Directional relationship witnesses for SI-admitted proposals, or explicit alternative provenance for hybrid-only proposals.
- Contextual assumptions, execution artifacts, oracle identity, and observed outcomes.
- Resource costs, including failed attempts and human intervention.
- Verdict and localized residuals, with uncertainty preserved.

A failed episode remains a first-class asset. It can reveal a missing constraint or a misleading hierarchy. An inconclusive episode must not be silently relabeled as either success or failure.

## 4. The restricted kernel remains stable

For a fully resolved source and target, the baseline structural admission predicate is:

`H(M1,M2) = (O1 = O2) AND R_S(S1,S2) AND R_A(A1,A2) AND R_B(B1,B2)`.

Each relation permits canonical identity, distinct immediate siblings, or a target descendant of the source in the relevant versioned tree. Unknown or unspecified fields do not become universal matches. Exact identity across all fields is the imitation case; a nontrivial transfer changes at least one of S, A, or B.

Neither CCC nor MDT is required to execute this predicate. Their proposed role is to improve the organization and selection of future transfer attempts, or to generate explicitly labeled extensions beyond the baseline. A learned operator cannot silently redefine Same, Sibling, Descendant, or fixed Operation.

A structural witness establishes admission under a particular hierarchy. It does not establish physical feasibility, semantic correctness, or task utility. These remain separate validation obligations.

## 5. CCC as a reusable coordination structure

CCC is used here in continuity with the broader SI research program. This paper proposes an IBMT-specific operational interface rather than redefining the full CCC theory or claiming a canonical implementation.

A CCC instance organizes coordinated conditions, dependencies, and feedback among method fields, contextual factors, and validation outcomes. Its purpose is to expose relations that independent field trees cannot represent adequately.

For example, a target Subject may be hierarchically admissible and a target State may independently be admissible, yet the combination may fail because the Subject lacks the capability required by that State transition.

An IBMT CCC instance may contain:

| Component | Proposed meaning |
|---|---|
| Scope | Task family and applicable operation contract |
| Participants | Field bindings, context predicates, capabilities, evidence sources |
| Relations | Required, incompatible, conditional, or unresolved dependencies |
| Feedback | Observed success, failure, or inconclusive outcomes |
| Control | Candidate routing, additional checks, or requests for missing evidence |
| Provenance | Supporting and contradicting episodes, versions, and review status |

CCC can support positive coordination by identifying jointly useful conditions, negative coordination by exposing incompatible combinations, and alternating coordination by requesting additional evidence before reconsidering a candidate. These are proposed control behaviors, not claims of established empirical performance.

## 6. MDT as a reusable differential organization

MDT is likewise retained as an existing SI structural concept. Its IBMT-specific interface organizes method-relevant differences across perspectives and granularities. The four baseline differential trees are a minimal organizational substrate, not a requirement to preconstruct every possible perspective.

An MDT-oriented transfer structure can record:

- The source and target distinctions that matter for a particular operation.
- Hierarchical localization of those distinctions.
- Recurrent delta patterns across related transfer episodes.
- Alternative perspectives that explain different outcomes.
- Boundaries at which a previously useful generalization ceases to hold.

A distinction between integer and floating-point keys, for example, may be less useful than a distinction between comparator-compatible and comparator-incompatible ordered domains. The latter is a method-relevant perspective for binary search, provided its usefulness is established independently.

MDT should preserve the native method record rather than overwrite it with a single preferred classification. Multiple organizational projections may coexist, and their validity is scoped to their intended task families.

## 7. Complementarity of CCC and MDT

MDT primarily supports the localization and organization of differences. CCC primarily supports coordination among relevant differences and contextual constraints. This division is an engineering hypothesis for IBMT, not an assertion that the two broader SI concepts have mutually exclusive functions.

| Question | MDT-oriented contribution | CCC-oriented contribution |
|---|---|---|
| What changed? | Localize a delta | Identify dependent changes |
| Where should we search? | Organize related candidates | Coordinate candidate constraints |
| Why did a transfer fail? | Locate a relevant distinction | Expose incompatible combinations |
| What can be reused? | Abstract recurring delta patterns | Preserve applicability conditions |

A reusable operator may reference both structures. For instance, it may select a target from an MDT-organized family and use a CCC condition set to decide which additional checks are required.

## 8. Transfer operators as first-class objects

A transfer operator is a versioned procedure for proposing or refining method adaptations. It is not merely a label for a cluster of successful examples.

A proposed operator contract is:

`T = (id, version, domain, trigger, input_contract, transform, guard, obligations, budget, evidence, status)`.

The transform emits candidate methods or validation tasks. Guards define the conditions under which the operator may be attempted. Obligations identify the tests still required. Evidence describes the scope in which the operator itself has been evaluated.

```yaml
id: transfer.ordered-key-domain
version: 0.1.0
status: candidate
operation: binary_search@1
trigger: target_key_domain_differs
input_contract:
  - source_method_validated
  - target_comparator_available
guards:
  - ordering_contract_compatible
  - data_sorted_under_target_comparator
transform:
  - bind_target_key_domain
  - bind_target_comparator
  - preserve_search_interval_invariant
obligations:
  - compare_against_linear_reference
  - test_empty_and_duplicate_inputs
  - test_ordering_edge_cases
evidence: []
```

This illustrative schema is not the normative specification. Its empty evidence list deliberately prevents the example from being mistaken for a validated operator.

An operator may be useful even if it produces no final method: it can identify a decisive missing precondition or cheaply rule out a family of candidates.

## 9. Residuals as the source of structural growth

A residual is an unresolved discrepancy relative to a stated expectation, model, or decision. It is not automatically a new intelligence structure.

| Residual class | Example | Candidate response |
|---|---|---|
| Admission residual | A useful LLM proposal is excluded by existing trees | Investigate missing perspective or hierarchy |
| Compatibility residual | All field relations pass but execution fails | Propose CCC dependency or guard |
| Localization residual | Failures cluster in a previously undifferentiated category | Propose MDT refinement |
| Validation residual | Oracle cannot distinguish correct and incorrect outcomes | Improve validation contract |
| Cost residual | Valid candidates require excessive search | Propose retrieval or pruning operator |
| Relay residual | A successful adaptation cannot be reproduced | Recover missing context and provenance |

Residual localization should identify the smallest defensible explanation, preserve alternatives, and distinguish observations from inferred causes. Repeated correlated failures are evidence for investigation, not proof of causality.

A single high-impact counterexample may justify immediate quarantine of an unsafe operator. Promotion of a general-purpose operator, by contrast, requires evidence beyond its discovery cases.

## 10. Perspective lifecycle and organizational restraint

IBMT-006 distinguishes persistent, on-demand, and emerging perspectives. The growth layer gives this distinction an operational lifecycle.

An on-demand perspective may be produced by an LLM, a domain plugin, or a human investigator to explain a particular residual. It should remain temporary unless evidence indicates reusable value. An emerging perspective is a candidate for persistent organization, not an automatically accepted new tree.

Promotion requires an explicit scope, reproducible relationship witnesses, supporting and contradicting episodes, a measurable reuse objective, and evaluation on cases not used to construct the perspective. Maintenance cost must be included.

Persistent perspectives can be revised or retired when their usefulness declines. Historical episodes retain the versions under which their decisions were made. This avoids retrospective rewriting of the evidence ledger.

The design principle is to grow useful organization rather than maximize the number of organizational dimensions.

## 11. Operator discovery and promotion lifecycle

A minimal lifecycle is:

`Observed pattern -> Candidate structure -> Candidate operator -> Evaluated operator -> Qualified operator -> Revised or retired operator`.

Qualification is always relative to a domain, version, and evaluation protocol. It is not universal validity.

```text
for each completed transfer episode:
    append episode to immutable evidence ledger
    localize residuals and record uncertainty
    update candidate pattern statistics

for each selected recurring pattern:
    propose a scoped CCC/MDT refinement or transfer operator
    freeze its definition and evaluation protocol
    evaluate on held-out task families under a fixed budget
    compare with the frozen baseline
    if conformance passes and predeclared utility criteria pass:
        register a qualified version with evidence and scope
    else:
        retain the candidate and failure evidence

for each deployed operator:
    monitor counterexamples, costs, and applicability drift
    quarantine on material contract violations
    revise only through a new version and renewed evaluation
```

Thresholds are deliberately left to the experimental protocol. They must be fixed before held-out evaluation, not selected retrospectively to favor a proposed operator.

## 12. Digital example: ordered-domain transfer

Consider a binary-search implementation originally validated on sorted integer arrays. Candidate targets include timestamp sequences, lexicographically ordered strings, and floating-point values.

The baseline SI kernel may admit these candidates through appropriate field hierarchies. An independent LLM may additionally identify comparator semantics, missing-value behavior, or inconsistent sorting as important contextual factors.

The following is a hypothetical episode sequence, not measured experimental data:

| Episode | Target | Potential observation | Learning opportunity |
|---|---|---|---|
| E1 | Sorted timestamps | Compatible ordering | Candidate domain substitution pattern |
| E2 | Sorted strings | Comparator-dependent ordering | Explicit comparator contract |
| E3 | Floating-point keys with NaN | Ordering assumptions may fail | Missing-value policy guard |
| E4 | Unsorted target sequence | Search invariant violated | Sortedness obligation |
| E5 | Duplicate keys | Return semantics ambiguous | First/last/any-match contract |

An MDT refinement could organize domains by ordering semantics rather than superficial data type. A CCC structure could connect comparator consistency, sortedness, equality semantics, and required return behavior. An operator could then propose a target binding and the corresponding validation obligations.

The example also exposes an important baseline: a generic binary-search routine with a comparator parameter may already solve the problem. If the learned operator merely rediscovers that interface, the result is method reuse or parameterization rather than evidence of novel algorithm discovery. The experiment must distinguish these outcomes.

## 13. Bio-inspired interpretation and its boundary

Repeated animal imitation and adaptation motivate the possibility that useful transfer patterns can become more readily available through experience. The digital architecture does not require a claim that animal brains literally implement CCC, MDT, or Subject-SOS records.

A cat adapting a jump to a different surface illustrates why a changed state may require a coordinated change in action conditions. It is a conceptual example, not a validated biomechanical model. Physical execution would require sensing, dynamics, safety constraints, and an appropriate controller.

Digital biomimetics is therefore a source of hypotheses. Executable digital tasks provide the initial controlled environment for testing them.

## 14. Heterogeneous intelligence and structural relay

The SI plane supplies explicit hierarchy-based candidates. The LLM plane may independently supply additional candidates or, in a separate role, evaluate contextual factors. Their agreement is not independent proof of correctness.

A useful LLM-only proposal can reveal a missing organizational perspective. A useful SI-only proposal can reveal a limitation of the LLM's retrieval or reasoning in a particular task. Failed proposals from either plane can expose common assumptions.

Structural relay converts a potentially useful insight into an explicit, reproducible artifact: a scoped relation, dependency, test, operator, or documented residual. Relay requires provenance and validation; copying an LLM explanation into a tree does not by itself constitute learning.

The receiving system must be able to inspect the artifact, replay its evidence, and reject or revise it without requiring access to the original conversation.

## 15. Experimental design: does the ability to learn grow?

The primary experiment compares systems with equal initial method libraries and matched evaluation budgets.

| Arm | Capability |
|---|---|
| A | Frozen exact imitation and retrieval |
| B | Frozen hierarchical IBMT kernel |
| C | Kernel plus accumulated validated methods, without learned operators |
| D | Kernel plus accumulated methods and qualified transfer operators |
| E | Optional heterogeneous SI–LLM system with the same operator-learning protocol |

A generic reusable implementation and unconstrained substitution should be included where relevant as additional baselines. For the primary C-versus-D comparison, match access to native methods and episode information; isolate the effect of operator organization rather than extra information.

Partition tasks by families before operator discovery. Use discovery tasks to construct operators, development tasks to tune them, and untouched evaluation families to estimate generalization. Record all candidate generation, execution, and human review costs. Use multiple seeds where stochastic components are present.

Primary measures include validated useful methods per fixed budget, success rate on held-out tasks, cost per validated method, and time to first validated method. Secondary measures include invalid candidate rate, residual localization accuracy where ground truth exists, maintenance cost, and regression rate. Report uncertainty and negative results.

The central comparison is not whether the growing system knows more examples, but whether it can use equivalent knowledge more effectively to learn further methods.

## 16. Testable hypotheses and falsification

| ID | Hypothesis | Evidence against the hypothesis |
|---|---|---|
| H-007a | Recurring validated transfer episodes can yield reusable scoped operators | Candidate operators fail to reproduce their claimed utility outside construction cases |
| H-007b | CCC-style coordination reduces incompatible candidate combinations | No reduction under matched coverage and budget, or unacceptable false exclusions |
| H-007c | Method-relevant MDT organization improves localization and retrieval | Generic hierarchies or flat retrieval perform equally well or better after costs |
| H-009a | Accumulated operators improve held-out method-learning efficiency beyond method accumulation alone | Arm D does not outperform Arm C under the predeclared utility criterion |
| H-009b | Residual-driven revision can recover utility after context changes | Revision causes persistent regressions or fails to recover performance |

These local identifiers refine the repository-level hypotheses H-007 and H-009; they do not replace the central registry. A failure in one domain limits the supported scope and may motivate a revised hypothesis. It must not be hidden by changing the evaluation target after the fact.

## 17. MVP roadmap and conformance

The first growth experiment should remain small:

1. Implement the fixed-operation kernel and its conformance suite.
2. Collect reproducible digital transfer episodes, including failures.
3. Manually propose one method-relevant differential refinement and one coordination guard.
4. Encode one candidate transfer operator with explicit validation obligations.
5. Freeze the operator and evaluate it against the matched baseline on held-out tasks.
6. Record promotion, rejection, or inconclusive status and preserve all evidence.

Minimum conformance requirements include deterministic replay for deterministic inputs, versioned operation identity, no wildcard interpretation of missing fields, preservation of original admission decisions, explicit operator scope, independent validation, and traceable rejection and retirement. A rejected operator must not silently remain active through a cached index.

Automatic CCC/MDT discovery, complex scoring, operation transfer, operator composition, and autonomous cross-domain evolution are deferred. This is a deliberate resource and identifiability constraint.

## 18. Open residuals and research boundaries

Several questions remain unresolved. How much evidence is sufficient for persistent organization? When should an apparent dependency become a hard guard rather than a soft routing preference? How can operator discovery avoid overfitting to a small set of tasks? Can operator composition remain interpretable when interactions multiply? How should conflicting perspectives be governed? Can the cost of maintaining learned structures exceed their future reuse value?

The system also faces the possibility of negative transfer, shared oracle errors, biased task selection, and feedback loops that preferentially collect evidence for already favored operators. Exploration budgets, independent test construction, counterexample retention, and periodic baseline comparisons are proposed mitigations, not guarantees.

A successful local digital experiment would establish evidence for a scoped mechanism. It would not establish general intelligence, biological equivalence, or unbounded self-improvement.

## 19. Relationship to the IBMT research program

- [IBMT-003 — Subject-SOS Method Representation](IBMT-003-Subject-SOS-Method-Representation.md): native method expression.
- [IBMT-004 — Method Clusters and Hierarchical Differential Trees](IBMT-004-Method-Clusters-and-Hierarchical-Differential-Trees.md): organizational substrate.
- [IBMT-005 — Hierarchical Method Transfer MVP Algorithm](IBMT-005-Hierarchical-Method-Transfer-MVP-Algorithm.md): stable baseline kernel.
- [IBMT-006 — Heterogeneous SI–LLM Dual-Plane Method Transfer](IBMT-006-Heterogeneous-SI-LLM-Dual-Plane-Method-Transfer.md): heterogeneous discovery and perspective lifecycle.
- [IBMT-008 — Method Learning Closure and Domain Boundaries](IBMT-008-Method-Learning-Closure-and-Domain-Boundaries.md): closure requirements.
- [IBMT-009 — Digital-First Method Learning Hypothesis](IBMT-009-Digital-First-Method-Learning-Hypothesis.md): experimental environment and strategy.
- [SPEC-006 — Transfer Residual and Structural Relay](../specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md): planned operational contract.
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md): planned evaluation governance.

The broader conceptual lineage includes MET, DGML-IFL, CEVI, CDE, Mountain-Echo Search, and Multi-Plane Organizational Intelligence. Connections to analogical reasoning, case-based reasoning, meta-learning, program synthesis, and learning to search deserve systematic comparative study. No priority or novelty claim is made here without that review.

## 20. Conclusion

IBMT proposes a progression from imitation to controlled hierarchical transfer, from transfer to validated experience, and from experience to reusable structures that may improve subsequent method learning.

CCC and MDT provide candidate structural mechanisms for organizing coordinated constraints and method-relevant differences. Residual localization identifies where existing organization is insufficient. Structural relay preserves discoveries in a form that can be inspected, tested, and reused. Independent evaluation determines whether these structures actually improve learning.

The decisive transition is not from a small method library to a large one. It is from accumulating answers to accumulating validated ways of finding further answers.

Whether this transition can be achieved efficiently, reliably, and across increasingly broad digital domains is the central open research question of growing transfer intelligence.

---

*Research status: This document specifies a proposed architecture and experimental program. Examples are illustrative; no empirical performance results or registered DOI are asserted. Relative links refer to the planned IBMT repository structure. CCC and MDT interfaces in this paper are local engineering proposals, subject to reconciliation with their upstream SI specifications.*
