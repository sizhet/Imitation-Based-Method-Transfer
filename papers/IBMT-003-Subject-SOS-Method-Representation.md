# IBMT-003 — Subject-SOS Method Representation

**A Minimal Object-Centric Representation for Imitation, Hierarchical Method Transfer, and Growing Method Intelligence**

| Metadata | Value |
|---|---|
| Research program | Imitation-Based Method Transfer (IBMT) |
| Research project | No. 100 |
| Authors | Sizhe Tan & GPT-Obot |
| Version | v0.1.0 |
| Research date | 2026-11-26 |
| Status | Proposed representation and engineering design; validation pending |
| License | Apache-2.0 |

## Abstract

Method learning requires a representation that is sufficiently explicit for computation, sufficiently flexible for incomplete knowledge, and sufficiently stable for reuse across organizational perspectives. IBMT proposes Subject-SOS, a four-slot representation consisting of a Subject, an initial State, an Operation, and a resulting State. The Operation is mandatory; the remaining slots may carry different degrees of semantic constraint. The representation supports imitation, controlled relaxation of equivalence constraints, hierarchical candidate generation, and the comparison of independently generated SI and LLM proposals. It separates native method records from organizational indexes, and distinguishes proposed transitions from observed or validated transitions. This paper defines the representation, its partial forms, contextual semantics, granularity, provenance, and interfaces to execution, validation, and structural Relay. It does not claim that four slots exhaust the semantics of all methods or that their structural similarity establishes practical applicability.

**Keywords:** Subject-SOS, method representation, structural intelligence, imitation, hierarchical transfer, partial knowledge, differential trees, digital biomimetics, method learning.

## 1. Motivation and scope

A method library should store more than names of algorithms. It should expose enough structure to answer which subject can perform an operation, under which initial conditions, and toward which resulting state. Without these distinctions, imitation and transfer become difficult to localize: a failed proposal might arise from a change in subject capability, initial conditions, target requirements, or operation semantics.

Conversely, requiring a complete world model before recording a method would make the entry cost unnecessarily high. Subject-SOS is intended as a minimal computational foothold between unstructured method descriptions and exhaustive executable specifications.

The design follows three principles:

- Preserve native method knowledge rather than replacing it with a classification tree.
- Allow partial knowledge without treating missing information as evidence of applicability.
- Separate candidate generation from execution and validation.

This paper establishes representation semantics. The detailed serialization contract belongs to [SPEC-001](../specs/SPEC-001-Subject-SOS-Method-Schema.md); hierarchical organization and transfer algorithms belong to IBMT-004 and IBMT-005.

## 2. Canonical Subject-SOS form

Let a method record have a semantic core

$$M=(S,A,O,B).$$

Its readable form is:

```text
Subject: StateA --Operation--> StateB
```

| Slot | Meaning | Typical content |
|---|---|---|
| S | Subject | Agent, program, solver, robot, or explicitly identified executing entity |
| A | StateA | Initial configuration, input, precondition, or problem state |
| O | Operation | Action, procedure, algorithm, transformation, or method template |
| B | StateB | Resulting configuration, output, postcondition, or intended goal |

The Subject is not necessarily a conscious agent. A program or a computational subsystem can occupy this role. A state need not be a complete snapshot of the world; it can be a projection relevant to the method.

The arrow is a representation of a transition claim or intention. It is not, by itself, a proof of causality, determinism, executability, or successful completion.

![Subject-SOS representation](../figures/Fig-003-Subject-SOS-Method-Representation.png)

*Figure 3. Planned illustration of the canonical and partial Subject-SOS forms.*

## 3. From SOS to Subject-SOS

The State–Operation–State (SOS) structure emphasizes transition retrieval. Adding an explicit Subject makes capability, authority, implementation, and perspective available as independent localization dimensions.

For example, a human, a robot, and a program may share an abstract operation label while possessing very different execution mechanisms. Subject-SOS prevents that shared label from silently implying interchangeable capabilities.

The Subject is also distinct from the observer or evaluator. A robot may execute an action while a camera observes the result and a separate validator determines whether the target condition was met. These roles belong in metadata or evidence records rather than being conflated with the executing Subject.

## 4. Complete and partial method knowledge

The Operation is mandatory in the IBMT method core. As a proposed MVP admission convention, at least one of the other three slots must be semantically constrained. This convention interprets the minimal two-element requirement as two informative slots in total, including Operation; it preserves capability-only examples such as “a cat can jump.” A stricter profile can require additional slots for executable transfer.

| Form | Example | Interpretation |
|---|---|---|
| S, A, O, B | Cat A: floor → jump → chair | Complete four-slot description, not necessarily executable |
| S, O | Cat A can jump | Capability claim |
| S, A, O | Cat A can jump from the floor | Initial-condition capability claim |
| S, O, B | Cat A can jump onto a chair | Target-oriented capability claim |
| A, O, B | Sorted sequence → binary search → matching index | Subject-unspecified transition template |
| A, O | Sorted sequence supports binary search | Input-oriented applicability claim |
| O, B | Binary search returns a matching index under appropriate conditions | Result-oriented method claim |

A record containing only an operation name is a vocabulary entry rather than a method record under this MVP convention. Partial records are valuable for discovery and retrieval, but a capability claim must not be automatically promoted to a verified transition.

## 5. Missingness and constraint semantics

An omitted field is ambiguous unless its semantics are declared.

| Slot status | Meaning | Transfer treatment |
|---|---|---|
| CONSTRAINED | A value or predicate is supplied | Evaluate the applicable relation |
| UNKNOWN | A relevant value exists but is not known | Record a residual; do not infer compatibility |
| UNSPECIFIED | The record does not state a value | Preserve the omission; request information if necessary |
| UNCONSTRAINED | The author explicitly imposes no restriction in this slot | Do not apply a slot filter; retain all other requirements |

UNCONSTRAINED is not a universal guarantee that every value works. It means that this particular representation does not restrict that slot. Execution contracts may still impose constraints.

The fixed Operation must be constrained and identifiable. A missing Operation is a malformed method record, not a wildcard search over arbitrary operations. Query patterns may use broader operation selectors, but such patterns are not themselves stored methods.

## 6. State representation and transition contracts

A state may be a symbolic value, typed object, set of predicates, numerical vector, reference to a native object, or a conjunction of constraints. For transfer, its meaning must be interpretable within a declared domain and granularity.

A useful distinction is between the observed initial state, the required precondition, the desired target, and the observed outcome. These should not overwrite one another.

For a binary-search method:

```text
A.required: finite sequence sorted under comparator c
A.observed: concrete sequence supplied at runtime
B.required: index i with c(sequence[i], target) = 0,
            or NOT_FOUND when no matching element exists
B.observed: actual returned result
```

The core A and B slots can refer to requirements, observations, or templates, provided their roles are explicit. A proposed target is not evidence that it was reached. A state predicate may also have a tolerance, temporal scope, units, and measurement procedure.

## 7. Operation identity and granularity

Operation identity is central to the first IBMT MVP. It must not be inferred solely from a shared verb or natural-language label.

An operation reference should identify its semantic contract, version, and abstraction level. For example, `search.binary.exact.v1` is different from `search.binary.lower_bound.v1` even though both use binary-search techniques.

The same operation may admit different implementations, provided they satisfy its declared contract. If the operation is defined at implementation granularity, a change in implementation may instead constitute a change of operation. This is a modeling decision that must be recorded before evaluating transfer.

Three illustrative levels are:

- Goal-level operation: locate an item.
- Method-level operation: exact binary search under a compatible ordering.
- Implementation-level operation: a particular versioned function.

The MVP fixes O at one declared level. Operation substitution, composition, and abstraction-level changes are deferred to [EXT-001](../extensions/EXT-001-Beyond-Fixed-Operation-Transfer.md).

## 8. Native method record and organizational projections

The four slots belong to the native method record. Differential trees and method clusters are organizational structures over references to those records. They must not erase native semantics or provenance.

A single method can participate in multiple perspectives: a sequence may be classified by element type, ordering properties, storage representation, or access cost. These projections need not agree, and they need not be persisted at the same time.

The initial MVP uses a small, manually curated set of trees for S, A, O, and B. The O tree supports organization and retrieval, while the fixed-operation transfer kernel does not relax operation identity. Additional perspectives are introduced only when their value is justified by evidence or immediate task requirements.

This separation is consistent with the Multi-Plane principle: native knowledge remains intact while organizational planes provide alternative access paths.

## 9. Contextual equivalence and containing

For a declared perspective P and tree version v, define the structural admission relation

$$R_{P,v}(x,y)=Same(x,y)\lor Sibling(x,y)\lor Descendant(x,y).$$

Here Descendant(x,y) means that the target y is a descendant of the source x. Sibling means distinct nodes sharing a designated immediate parent. The direction is deliberate; reverse containment is not admitted automatically.

The relation is an organizational predicate, not a proof of semantic equivalence. In particular, siblings may differ in a method-critical property, and descendants may impose additional constraints that make an operation infeasible.

A method-relevant perspective should therefore declare its context, granularity, relation semantics, and known limitations. For example, a sorted sequence of strings and a sorted sequence of integers may be equivalent for an abstract binary-search contract but not for an implementation restricted to integer comparisons.

The CEVI research direction motivates this distinction between contextual equivalence and unconditional equality. UTN motivates explicit identity, type, and address resolution. Neither requires the MVP to implement an entire external framework.

## 10. Subject-SOS as a transfer proposal interface

Let the source and target be

$$M_1=(S_1,A_1,O_1,B_1),\qquad M_2=(S_2,A_2,O_2,B_2).$$

For complete constrained records, the basic SI admission rule is

$$O_1=O_2\ \land\ R_S(S_1,S_2)\ \land\ R_A(A_1,A_2)\ \land\ R_B(B_1,B_2).$$

Equality of O refers to the declared operation identity and contract. Each relation is evaluated against its declared perspective and version. The unchanged-slot case is admitted by Same; strict imitation is the limiting case in which all relevant constraints are preserved.

For partial records, a three-valued evaluation (PASS, FAIL, UNRESOLVED) is recommended. A known failure rejects the candidate under the selected SI rule. Missing information needed for a required comparison yields UNRESOLVED. Explicitly unconstrained query slots may be skipped under a declared policy, but do not create positive evidence. Only candidates satisfying all required checks receive SI formal-proposal status.

A proposal is still not a validated method. Cross-slot compatibility, resource requirements, and execution conditions may remain unresolved.

## 11. Cross-dimensional compatibility residuals

Independent slot comparisons do not establish joint feasibility. Consider a cat that can jump from a dry floor to a chair. A target subject may be a sibling in the subject tree, a wet floor may be close in the initial-state tree, and a taller platform may be close in the target-state tree. Yet the combined transition may be unsafe or infeasible.

IBMT records such gaps as cross-dimensional compatibility residuals rather than forcing every combination into a new tree.

In digital computation, analogous residuals include incompatible comparators, insufficient numeric precision, missing random access, and conflicting postconditions. These are often more useful than generic similarity scores because they identify concrete conditions for verification.

## 12. Illustrative machine-readable record

The following JSON is an illustrative design, not a normative schema. The exact field names and validation rules will be governed by SPEC-001.

```json
{
  "method_id": "method.binary-search.integer.v1",
  "revision": 1,
  "subject": {
    "status": "CONSTRAINED",
    "ref": "subject.generic-search-program"
  },
  "state_a": {
    "status": "CONSTRAINED",
    "ref": "state.sorted-integer-sequence-with-target",
    "role": "PRECONDITION"
  },
  "operation": {
    "status": "CONSTRAINED",
    "ref": "operation.binary-search.exact.v1",
    "granularity": "METHOD_CONTRACT"
  },
  "state_b": {
    "status": "CONSTRAINED",
    "ref": "state.matching-index-or-not-found",
    "role": "POSTCONDITION"
  },
  "context_ref": "context.finite-random-access-sequence.v1",
  "record_status": "PROPOSED",
  "evidence_refs": [],
  "source_method_refs": []
}
```

The empty evidence list is intentional: this example has not been executed by an IBMT implementation. Stable references are illustrative local identifiers, not registered UTN identifiers.

## 13. Worked transfer examples

### 13.1 Bio-inspired capability and transition

A partial record states that Cat A can jump. A fuller record describes a particular observed jump from a floor to a chair. The latter can support a proposal for another cat to jump to a low platform, provided the selected organizational relations admit the substitutions.

The partial record alone cannot establish the required height, traction, or health conditions. This example is a conceptual biomimetic illustration, not a proposal to conduct animal experiments.

### 13.2 Binary search

| Slot | Source | Target |
|---|---|---|
| S | Generic search program | Same program or compatible implementation |
| A | Sorted integer sequence with target | Sorted timestamp sequence with target |
| O | Exact binary-search contract | Same contract |
| B | Matching index or NOT_FOUND | Same result contract |

If the implementation supports the target comparator and the sequence satisfies the ordering precondition, the transfer can be tested using an independent linear-search oracle. If the implementation is integer-specific, an adapter or implementation change may be required; whether that preserves O depends on the declared operation granularity.

### 13.3 Formal reasoning

A proof system may transfer an induction template from one natural-number proposition to another. The initial state contains the proposition and assumptions; the operation is a declared induction strategy; the target state is a checked proof. The strategy does not guarantee that a suitable induction hypothesis exists. A proof checker, rather than an LLM assertion, provides the relevant formal evidence.

## 14. SI–LLM interoperability

Subject-SOS supplies a common proposal interface for heterogeneous generators. The SI generator retrieves native methods and evaluates explicit relations. The LLM generator may independently propose a target transition under the same fixed-operation contract or evaluate method-relevant contextual factors on demand.

Both generators should return the semantic core, source references when available, assumptions, provenance, and unresolved conditions. The LLM may suggest a candidate outside the current tree neighborhood. Such a candidate remains a hybrid proposal; it must not be falsely labeled as passing the SI structural rule.

Candidate fusion requires semantic alignment at the declared granularity. Textual similarity alone is insufficient for deciding that two proposals are identical. Agreement is a signal for investigation, not independent proof of correctness. Validated differences may motivate new perspectives or corrections to existing organization.

## 15. Evidence, identity, and lifecycle

A method record and a transfer proposal are distinct objects. Multiple proposals can refer to the same source and target core while differing in rationale, assumptions, or evidence. Preserve those differences rather than collapsing provenance.

A minimal proposal lifecycle is:

```text
RAW_CANDIDATE -> FORMAL_TRANSFER_PROPOSAL -> TESTED_PROPOSAL
                                            |-> VALIDATED_METHOD
                                            |-> FALSIFIED_PROPOSAL
                                            |-> INCONCLUSIVE
```

The formal-proposal transition is governed by the declared admission policy (SI or hybrid). Validation is scoped to the actual contract, test conditions, and evidence. A failed test may falsify a proposal under a particular condition without proving that the operation can never work. Inconclusive results remain explicit.

Revisions should retain previous identities or version references, so that historical evidence remains interpretable after a tree or method contract changes. The execution and evidence contract is elaborated in [SPEC-005](../specs/SPEC-005-Execution-Validation-and-Evidence-Contract.md).

## 16. From method records to growing transfer intelligence

A validated method can be added to the native library. Repeated validated transfers may additionally reveal a reusable substitution rule, a missing precondition, or a method-relevant perspective. These are candidate transfer operators rather than merely new method instances.

For example, successful binary-search transfers across element types may suggest that comparator compatibility and ordering are more useful organizational properties than nominal element type. A counterexample may expose the limits of that rule. A future CCC or MDT structure could capture recurring dependencies and guide subsequent candidate generation.

The distinction is essential: storing more records does not demonstrate that the system has learned to generate better methods. Operator growth must be evaluated on later tasks not used to construct the operator, including the costs of maintaining the new structure.

## 17. MVP conformance and research questions

The initial representation should support deterministic parsing, reference resolution, mandatory-operation checks, explicit missingness, operation-version matching, and provenance preservation. A minimal conformance suite should include:

| Test | Expected behavior |
|---|---|
| Complete valid record | Accepted as a well-formed record, not automatically validated |
| Subject plus Operation | Accepted as partial capability knowledge |
| Operation alone | Rejected as a method record under the minimal profile |
| Missing Operation | Rejected |
| Unknown required state | Preserved; transfer check unresolved |
| Same label, different operation contract | Not treated as fixed-operation identity |
| All tree relations pass, joint precondition fails | Proposal may be admitted structurally; execution validation fails |
| LLM-only candidate outside tree | Preserved with distinct provenance and admission status |
| Tree revision | Historical proposal retains original tree-version references |

Open questions include whether the four-slot core is adequate across domains, which granularity yields useful transfer, how much context belongs in native states versus external contracts, and whether partial knowledge can improve discovery without increasing validation costs excessively.

These are proposed tests and questions, not reported experimental results.

## 18. Digital-first implementation boundary

The first implementation should use a small digital domain with explicit operation contracts and independently checkable outcomes. A JSON method library, a versioned tree index, a deterministic relation evaluator, and a test harness are sufficient starting components. No LLM, distributed search infrastructure, robot, or complete world model is required for representation conformance.

A later hybrid implementation can use the same record format and compare SI and LLM proposals under controlled candidate and validation budgets. Domain plugins can translate method records into executable tasks and return evidence without changing the core representation.

This is the practical role of Subject-SOS in the Digital-First Method Learning Hypothesis: reduce the cost of entering a verifiable learning loop while leaving richer semantics available through explicit extensions.

## 19. Related research and limitations

Subject-SOS is conceptually related to state-transition systems, planning operators, precondition/postcondition contracts, case-based reasoning, analogical reasoning, and object-centric representations. Its proposed contribution within IBMT is the integration of a subject-explicit partial method core with hierarchical transfer, heterogeneous proposal generation, and evidence-driven structural Relay.

A systematic literature comparison is still required. No claim of historical priority, biological fidelity, universal expressiveness, or superior performance is made here. The representation is deliberately incomplete for stochastic, concurrent, multi-agent, continuous-control, and socially negotiated methods unless additional contracts are supplied.

## 20. Conclusion

Subject-SOS provides a small common language for storing, retrieving, comparing, proposing, and validating method knowledge. Its value lies not in reducing every method to four fully specified fields, but in making the principal transfer dimensions explicit while preserving uncertainty and domain-specific semantics.

By separating native records from organizational projections, operation identity from implementation detail, and proposals from evidence, the representation provides a foundation for the IBMT kernel without requiring a comprehensive world model. It also offers an interface through which implicit LLM method knowledge may be expressed, tested, and selectively relayed into persistent SI structures.

The immediate objective is representation conformance and a small digital transfer experiment. The longer-term hypothesis is that a growing collection of validated methods and transfer experiences can support the growth of reusable method-generation operators.

## Internal research navigation

- Previous: [IBMT-002 — From Imitation to Method Transfer](IBMT-002-From-Imitation-to-Method-Transfer.md)
- Next: [IBMT-004 — Method Clusters and Hierarchical Differential Trees](IBMT-004-Method-Clusters-and-Hierarchical-Differential-Trees.md)
- Algorithm: [IBMT-005 — Hierarchical Method Transfer MVP Algorithm](IBMT-005-Hierarchical-Method-Transfer-MVP-Algorithm.md)
- Hybrid: [IBMT-006 — Heterogeneous SI–LLM Dual-Plane Method Transfer](IBMT-006-Heterogeneous-SI-LLM-Dual-Plane-Method-Transfer.md)
- Specification: [SPEC-001 — Subject-SOS Method Schema](../specs/SPEC-001-Subject-SOS-Method-Schema.md)
- Research: [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md)

*Repository links refer to the planned v0.1.0 structure; some companion assets may not yet exist during drafting.*
