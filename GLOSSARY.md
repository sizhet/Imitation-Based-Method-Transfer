# IBMT — Glossary and Semantic Reference

**Project:** Imitation-Based Method Transfer (IBMT)  
**Subtitle:** From Bio-Inspired Imitation to Hierarchical Method Transfer and Growing Method Intelligence  
**Research Project:** No. 100  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** 0.1.0  
**Status:** Proposed research terminology; runtime conformance and empirical qualification pending.

## 1. How to use this glossary

This glossary is a semantic navigation layer, not a replacement for the specifications. Where an informal explanation, illustration or extension conflicts with a core specification, the applicable versioned specification governs conformance. Terms inherited from the broader Structural Intelligence (SI) research program are defined here only in their IBMT-specific operational sense.

Labels: **Core** = baseline contract or definition; **Research** = proposed mechanism or hypothesis; **Extension** = optional capability outside the first MVP; **Governance** = evidence or research management convention. None of these labels establishes empirical truth.

Start with [README](README.md), [START-HERE](START-HERE.md), or the [asset map](CONTENTS.md).

## 2. Foundations and method representation

| Term | Meaning in IBMT |
|---|---|
| IBMT | **Imitation-Based Method Transfer**: a specification-first research program investigating controlled transfer and the possible growth of method-learning capability. |
| Digital biomimetics | Research strategy that abstracts useful mechanisms from biological behavior into testable digital structures; not a claim that the brain implements IBMT. |
| Imitation | Reuse of a method with all three variable slot relations SAME and the same Operation, subject to admission conditions. |
| Method | A scoped assertion about a subject, initial state, operation and terminal state; not necessarily executable or true. |
| Subject-SOS | Canonical representation `Subject: StateA Operation StateB`, or `M = (S, A, O, B)`. |
| Subject (S) | Actor, object or task entity to which the method applies, according to the declared domain semantics. |
| StateA (A) | Initial-state or precondition abstraction; need not be a complete world snapshot. |
| Operation (O) | Mandatory versioned semantic contract at a declared granularity; distinct from an implementation or a verb label. |
| StateB (B) | Intended terminal-state or postcondition abstraction; not evidence of an observed result. |
| Domain | Declared interpretation and namespace for method entities and contracts. |
| Method contract | Explicit obligations, scope and expected behavior of a method or operation. |
| Implementation variant | A concrete realization of a semantic method; different variants may share a canonical tuple while exhibiting different correctness or cost. |
| Canonical identity | Resolved, versioned entity identity, not text similarity. Complete tuple identity uses domain and ordered S/A/O/B references. Candidate identity also accounts for task context and applicable contract version. |
| Registry | Versioned authoritative resolution of entity references, roles, domains and contracts. |
| Reference | An identifier and revision pair pointing to a specific registered object. |
| Provenance | Traceable origin and source references; not a certificate of correctness. |

### Binding modes (Core)

| Mode | Meaning |
|---|---|
| constrained | Explicit resolved constraint reference, or a reference requiring resolution before use. |
| unknown | Relevant value is not known. |
| unspecified | Value has not been supplied. |
| unconstrained | Deliberately no constraint on that slot in the assertion's scope. |

Operation must be constrained, and at least one of S/A/B must be constrained. A complete method has all four slots constrained and resolved. None of the three incomplete modes is an implicit wildcard for the baseline kernel. Partial knowledge may be retained without being admitted as an executable transfer.

Authority: [SPEC-001](specs/SPEC-001-Subject-SOS-Method-Schema.md), [IBMT-003](papers/IBMT-003-Subject-SOS-Method-Representation.md).

## 3. Method organization and differential relations

| Term | Meaning in IBMT |
|---|---|
| Method cluster | Scoped collection of related methods organized around a historical method or abstract template anchor, with a declared operation and perspective. |
| Anchor | Explicit reference establishing the cluster's organizing basis; not necessarily a validated executable method. |
| Differential tree | Rooted, role-specific organization of entity differences under a perspective; baseline nodes have unique mappings and a single parent except the root. |
| Four differential trees | Subject tree (T_S), StateA tree (T_A), Operation tree (T_O), StateB tree (T_B). These are role trees, not type/constraint/procedure trees. |
| Differential edge | Parent-child link with a declared delta, supporting assertions and scope. |
| Perspective | Semantic viewpoint under which distinctions and relations are relevant to a task family. |
| Granularity | Level of abstraction at which a method, state, relation or perspective is represented. |
| SAME | Canonical identity under the pinned tree and applicable scope. Missing mappings remain unresolved. |
| SIBLING | Distinct nodes sharing an immediate parent, with applicable edge assertions. |
| DESCENDANT | Target is a strict descendant of the source along an applicable directed path. The reverse is not automatically admitted. |
| Relation witness | Trace of the organization, tree, role, perspective, nodes, relation, path, assertions and context supporting a relation decision. |
| Organization snapshot | Immutable revision pinning registry, method and evidence snapshots, cluster and role trees. |
| Native record | Canonical method assertion; organizational projections reference rather than overwrite it. |
| Method-relevant hierarchy | Research hypothesis that organization by transfer-relevant distinctions improves discovery or localization relative to generic organization. |

SAME, SIBLING and DESCENDANT are not collectively an equivalence relation. Sibling is not transitive; descendant is directional. Tree membership does not establish behavioral substitutability.

Authority: [SPEC-002](specs/SPEC-002-Method-Cluster-and-Differential-Tree-Schema.md), [IBMT-004](papers/IBMT-004-Method-Clusters-and-Hierarchical-Differential-Trees.md).

## 4. Transfer kernel and candidate semantics

| Term | Meaning in IBMT |
|---|---|
| Method transfer | Generation and investigation of a method assertion adapted from a source to a target context. |
| Fixed-Operation transfer | Baseline profile requiring identical resolved Operation references for source, target, task and cluster. |
| Hierarchical transfer | Baseline transfer using SAME, SIBLING or DESCENDANT relations for each of S, A and B. |
| Nontrivial transfer | Admitted source path with at least one non-SAME variable slot. |
| Raw candidate | Proposed tuple or draft not yet admitted by the relevant gates. |
| Formal Transfer Proposal | Complete resolved candidate with a passing baseline admission path; validation remains required. |
| Joint constraint | Cross-slot or contextual obligation that cannot be inferred from separate tree relations alone. |
| Admission | Structural and contractual eligibility decision, not proof of execution correctness. |
| PASS / FAIL / UNRESOLVED | Three-valued gate outcomes. Any known failure dominates; otherwise unknown obligations prevent admission. |
| Source path | Source-specific witness and provenance for a candidate, including imitation or nontrivial transfer classification. |
| Candidate key | Structured semantic identity used for deduplication; not an implementation hash. |
| Stored / unstored tuple | Whether the semantic tuple already occurs in the pinned library; unstored does not imply algorithmic novelty. |
| Bounded enumeration | Deterministic exploration of finite source and target domains under declared resource limits. |
| Work profile | Versioned accounting rules for charged kernel operations, e.g. ref-v1. |
| COMPLETE | Enumeration completed within the declared request scope. |
| TRUNCATED | Enumeration stopped under a limit; unseen candidates remain unknown. |
| CONFIGURATION_ERROR | Invalid request or inconsistent configuration; distinct from candidate rejection. |
| Advanced transfer | Explicit extension involving operation changes, adapters, composition or learned transformation grammar. |

For complete source and target methods, define R(x,y) as SAME or SIBLING or DESCENDANT(target y, source x), under the pinned role tree. The baseline requires fixed O and R(S1,S2), R(A1,A2), R(B1,B2), plus applicable scope and joint constraints. All gates must pass. The formula is shorthand for the three-valued contract, not a replacement for it.

Authority: [SPEC-003](specs/SPEC-003-Hierarchical-Transfer-Kernel.md), [IBMT-005](papers/IBMT-005-Hierarchical-Method-Transfer-MVP-Algorithm.md), [EXT-001](extensions/EXT-001-Beyond-Fixed-Operation-Transfer.md).

## 5. Heterogeneous intelligence and organization planes

| Term | Meaning in IBMT |
|---|---|
| SI | Structural Intelligence; in the baseline, explicit representation, organization, relations and constrained computation. |
| LLM | Large language model; a potential independent proposal generator or contextual evaluator. |
| Pure SI | Baseline generation without LLM assistance in candidate discovery or selection. |
| Independent generation | SI and LLM generate under the same task contract without seeing each other's candidate outputs before the generation boundary. Not statistical independence. |
| Contextual evaluator | Separate LLM role assessing assumptions, relevance or priorities; cannot override hard gates or act as the sole oracle. |
| Dual-plane transfer | Heterogeneous discovery through separate SI and LLM routes with common task and evidence contracts. |
| Common task gate | Shared schema, resolved identity, scope and operation requirements for hybrid candidates. LLM-only candidates need not satisfy the SI hierarchy. |
| Candidate fusion | Semantic-key union preserving all source paths, implementation variants and provenance. |
| SI-only / shared / LLM-only | Candidate-set membership relative to observed generator outputs; neither overlap nor uniqueness proves validity. |
| Exposure log | Record of what information each generator or evaluator received and when. |
| Round-robin-v1 | Proposed deterministic allocation of validation opportunities across generator queues, with deduplication. |
| Organizational plane | Operational projection or index providing a distinct access or coordination route over native records. |
| Mountain-Echo Search (MES) | Calling–Echoing–Grouping research mechanism for horizontal discovery; full distributed MES is outside the first MVP. |
| Echo | Scoped response from an organizational plane, carrying references and supporting evidence; silence is not a negative result. |
| Persistent perspective | Maintained organization justified by repeated usefulness and maintenance cost. |
| On-demand perspective | Temporary task-specific organization or contextual evaluation. |
| Emerging perspective | Candidate for persistence based on recurring residuals and prospective reuse; requires qualification. |

Authority: [SPEC-004](specs/SPEC-004-SI-LLM-Dual-Plane-and-Candidate-Fusion.md), [EXT-002](extensions/EXT-002-Perspective-Lifecycle-and-On-Demand-LLM.md), [EXT-003](extensions/EXT-003-Multi-Plane-Organizational-Method-Transfer.md).

## 6. Execution, evidence and validation

| Term | Meaning in IBMT |
|---|---|
| Domain plugin | Domain-specific adapter for preparation, execution, observation and validation obligations under shared contracts. |
| Independent oracle | Verification mechanism with sufficient independence from the implementation under test; its own assumptions and limits must be recorded. |
| Validation plan | Frozen scope, implementation, cases, oracle, resources and decision criteria established before execution. |
| Evidence envelope | Versioned record linking candidate, implementation, context, plan, observations, verdict and provenance. |
| VALIDATED | Evidence supports the declared implementation claim within the tested scope; not universal correctness. |
| FALSIFIED | A decisive counterexample contradicts the declared claim under applicable conditions. |
| INCONCLUSIVE | Available observations cannot justify either decisive verdict. |
| NOT_TESTED | No qualifying test was performed. |
| Counterexample | Reproducible observation contradicting a specified obligation or claim within its scope. |
| Regression test | Rechecks previously established behavior after a change. |
| Qualification | Separate evidence-governed evaluation of a proposed method, structure or operator for its intended reuse scope. |
| Promotion | Reviewed versioned inclusion into a qualified library or structure; not automatic after one passing test. |
| Fixture | Bounded illustrative test setup; not a substitute for integrated conformance or controlled empirical comparison. |
| Held-out task | Task excluded from construction and qualification of the mechanism being evaluated. |
| Conformance | Agreement of implementation behavior with applicable normative requirements. |
| Scoring | Optional prioritization under resource constraints; cannot override hard admission or validation. |
| Decision depth | Adaptive amount of checking, probing or evaluation before a decision. |
| Pre-confidence | Provisional expectation guiding low-cost probing; not calibrated probability or proof. |

Authority: [SPEC-005](specs/SPEC-005-Execution-Validation-and-Evidence-Contract.md), [EXT-004](extensions/EXT-004-Method-Transfer-Scoring-and-Decision-Depth.md).

## 7. Residuals, structural evolution and relay

| Term | Meaning in IBMT |
|---|---|
| Residual | Addressable gap, discrepancy, unmet obligation or unresolved evidence condition. |
| Intelligence Residual | Gap in available knowledge, organization, method or control capability; a possible source of structural improvement. |
| Localization | Narrowing a residual to relevant objects, conditions, paths or mechanisms; not necessarily causal attribution. |
| Differential probing | Targeted comparison or intervention to discriminate competing explanations. |
| CCC | In IBMT, an inherited SI coordination structure organizing coupled conditions, dependencies and feedback across fields and context. Positive, negative and alternating coordination are proposed behaviors. |
| MDT | In IBMT, an inherited SI differential organization of method-relevant distinctions across perspectives and granularities. |
| Transfer operator | Scoped reusable transformation with explicit inputs, preconditions, outputs, resource limits, provenance and qualification obligations. |
| Structural delta | Proposed versioned change to methods, trees, clusters, perspectives, CCC, MDT or operators. |
| Structural relay | Evidence-preserving transfer and reviewed integration of a structural delta into a subsequent snapshot. |
| Atomic publication | Coordinated update committed as a unit only after required checks. |
| Rollback | Restoring a previously qualified snapshot without erasing intervening history. |
| Collective Learning | Distributed research contribution, comparison, qualification and reuse through shared contracts and evidence. |
| Relay Piece (RP) | Independently addressable research contribution with scope, inputs, outputs, validation and integration conditions. |
| Explicit Leftover | Deliberately recorded unresolved work, not an implicit claim of completeness. |

Residual states: **OPEN**, **PROBING**, **LOCALIZED**, **DEFERRED**, **RESOLVED**, **SUPERSEDED**. A localized residual may still lack a causal explanation or qualified fix. Resolution requires evidence appropriate to the residual's scope.

Evidence residual categories: E-PREP (preparation/dependencies), E-SCOPE (contract scope), E-IMPL (implementation), E-COMPAT (joint compatibility), E-ORACLE (oracle), E-RESOURCE (resources), E-OBS (observation), E-STRUCT (structure), E-SEC (security).

CCC and MDT are retained as inherited names rather than assigned new acronym expansions. Their IBMT interfaces are proposed, and automatic discovery is not a first-MVP requirement.

Authority: [SPEC-006](specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md), [IBMT-007](papers/IBMT-007-Growing-Transfer-Intelligence-CCC-and-MDT.md).

## 8. Method learning, growth and domain boundaries

| Term | Meaning in IBMT |
|---|---|
| Method-learning episode | Task-scoped discovery, admission, execution, validation and residual processing with traceable outcomes. |
| Method-learning closure | Evidence and reviewed updates from one episode become usable inputs to a subsequent episode, while earlier snapshots remain reproducible. |
| Method knowledge accumulation | Addition of methods, evidence or organized knowledge to a library. |
| Growing Method Intelligence | Research hypothesis that the ability to discover, generate, validate and transfer methods itself improves through qualified reusable structures. |
| Digital-First | Prioritize controllable, executable and verifiable digital environments for early method-learning breakthroughs. |
| Digital-Only | Restriction to digital domains; not the IBMT research thesis. |
| Closure readiness | Expressibility, transferability, executability, verifiability and relayability of a domain under a declared scope. |
| Grounding | Explicit connection between symbolic assertions and physical entities, observations and conditions. |
| Embodied transfer | Transfer involving physical action, sensing and environmental constraints; requires domain-specific evidence and authorization. |
| MVP | Minimum viable product/research prototype; first target is a reproducible digital closure through G2, not autonomous general intelligence. |
| Spec-First | Establish explicit contracts before implementation. |
| Conformance Before Runtime | Establish structural conformance before treating integrated runtime results as evidence of the intended architecture. |
| Bottom-Up | Begin with bounded concrete examples and expand from observed requirements. |
| Residual-First | Prioritize structural changes motivated by localized gaps and evidence rather than speculative completeness. |

Growth comparison: A = original library; B = expanded library; C = the same expanded library plus qualified operators. B−A estimates the knowledge accumulation contribution; C−B tests the operator contribution under matched held-out tasks and resource constraints. These are proposed comparisons, not observed growth results.

Authority: [IBMT-008](papers/IBMT-008-Method-Learning-Closure-and-Domain-Boundaries.md), [IBMT-009](papers/IBMT-009-Digital-First-Method-Learning-Hypothesis.md), [IBMT-010](papers/IBMT-010-From-Method-Transfer-to-Growing-Method-Intelligence.md), [EXT-005](extensions/EXT-005-From-Digital-Method-Learning-to-Embodied-Intelligence.md).

## 9. Scientific governance and identifiers

| Identifier | Meaning |
|---|---|
| IBMT-001–010 | Core research papers. |
| SPEC-001–006 | Proposed normative engineering specifications. |
| EX-001–006 | Bottom-up examples and bounded labs. |
| EXT-001–005 | Optional research extensions. |
| C-001–014 | Registered structural claims. |
| EV-001–011 | Evidence inventory entries. |
| H-001–010 | Research hypotheses or conditional proposition checks. |
| OQ-001–028 | Open questions. |
| OR-001–020 | Research-level open residuals, distinct from runtime residual records. |
| RP-001–009 | Proposed IBMT-local relay research packages. |
| G0–G5 | Roadmap gates: conformance, enumeration, closure, hybrid comparison, operator qualification, domain extensibility. |
| P0 / P1 / P2 | Research priorities: MVP, core research, advanced relay; not the EXT-002 comparison group labels. |

Evidence classes: DEF (definition), PROP (derivation), FIX (bounded fixture observation), HYP (empirical hypothesis), VIS (vision). Evidence levels: E0 rationale; E1 specification/derivation; E2 executable fixture; E3 integrated conformance; E4 controlled held-out evaluation; E5 independent replication or qualified cross-domain evidence. These levels describe evidence scope, not a numerical probability of truth.

Claim lifecycle: DRAFT, ACTIVE, UNDER_REVIEW, SUPERSEDED, WITHDRAWN. Reaffirmation returns a reviewed claim to ACTIVE; ACTIVE does not mean proven.

See [claims and evidence](research/CLAIMS-AND-EVIDENCE.md), [claim registry](research/STRUCTURAL-CLAIMS-REGISTRY.md), [hypotheses](research/TESTABLE-HYPOTHESES.md), [open questions](research/OPEN-QUESTIONS.md), [baselines](research/BASELINES-AND-RELATED-WORK.md), [roadmap](research/MVP-VALIDATION-ROADMAP.md), and [residuals and relay](research/OPEN-RESIDUALS-AND-RELAY.md).

## 10. Semantic distinctions and illustration corrections

| Do not conflate | Required distinction |
|---|---|
| Similarity and equivalence | Similarity suggests investigation; equivalence requires declared semantics and scope. |
| Structural admission and validation | A passing relation and joint gate does not establish correctness. |
| Operation and procedure | Operation is the semantic contract; procedures are realizations. |
| Unknown and false | Missing evidence is not a negative finding. |
| Candidate and qualified operator | A proposed transformation is not authorized for general reuse. |
| Independent generation and independent evidence | Separate generation routes can share errors; oracle evidence is still required. |
| Generic reuse and new method learning | Rebinding a generic implementation does not by itself demonstrate new learning capability. |
| More methods and growing intelligence | Library expansion must be separated from improved discovery ability. |
| Symbolic feasibility and physical safety | Digital or simulated success does not authorize physical action. |

The canonical tuple is **(S,A,O,B)**, not (S,O,C,P). The four trees correspond to these roles. IBMT expands to **Imitation-Based Method Transfer**. The binary-search fixture uses `FindFirstEqual@1`, with the smallest matching index, or −1 when absent; arbitrary-match search and undeclared epsilon equality are not equivalent. See [EX-002](examples/EX-002-Binary-Search-Method-Transfer-Lab.md). Figures are explanatory assets, not normative definitions or empirical evidence; inconsistent labels must be corrected before release.

## 11. Glossary maintenance

When proposing a new term or changing an existing definition, record its scope, authority, affected claims and specifications, motivating residual, and migration implications. Preserve historical meanings with version references. Do not silently promote extension vocabulary into baseline requirements. Check the figure index and publication assets for semantic drift at release time.

> Keep identity explicit, relations directional, evidence scoped, and intelligence growth testable.
