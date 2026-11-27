# IBMT-008 — Method Learning Closure and Domain Boundaries

**Imitation-Based Method Transfer (IBMT)**  
**Subtitle:** From Structural Transfer Proposals to Executable, Verifiable, and Relayable Method Learning  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Research Project:** No. 100  
**Initiated:** 2026-11-26  
**Status:** Specification-first research proposal; empirical validation pending  
**License:** Apache-2.0

## Abstract

A structural method transfer algorithm can generate a plausible target method without possessing the machinery needed to execute or validate it. This distinction is fundamental to Imitation-Based Method Transfer (IBMT). The same Subject-SOS representation and hierarchical transfer kernel may be applicable to digital computation, software engineering, formal reasoning, robotics, animal-inspired behavior, and everyday activities, while the cost and feasibility of completing a learning loop differ substantially across these domains. This paper introduces **Method Learning Closure** as a scoped transition from a transfer question to a tested, evidence-bearing, reusable method or an explicitly localized residual. It proposes a universal-kernel hypothesis, domain-specific execution and validation plugins, a five-dimensional Closure Readiness profile, and an evidence contract that prevents structural admission from being confused with practical success. Digital environments are prioritized because many provide controllable states, executable operations, reproducible observations, and relatively inexpensive counterexamples. This priority is an engineering strategy, not a claim that digital intelligence is inherently superior or that physical-world understanding is unnecessary for embodied tasks. The paper defines a staged MVP and comparative experiments for investigating when method transfer becomes method learning, and when accumulated learning can support growing method intelligence.

**Keywords:** method learning, hierarchical transfer, Subject-SOS, domain plugin, digital biomimetics, execution, falsification, closure readiness, structural relay.

## 1. The central problem

The preceding IBMT papers develop a compact method representation, method clusters, hierarchical differential trees, a fixed-operation transfer kernel, and a heterogeneous SI–LLM proposal architecture. These mechanisms address the discovery and admission of candidate methods. They do not automatically supply an execution environment or a reliable criterion of success.

Consider three superficially similar transfers:

- Binary search over sorted integers to binary search over sorted timestamps.
- A robot grasping one rigid object to grasping another object of similar shape.
- A cat jumping between two surfaces to a cat jumping across a different gap.

Each can be described as a change in subject, initial state, or target state while preserving an operation at a selected abstraction level. Yet the first may be tested in milliseconds using an independent oracle; the second may require calibrated sensors, a controller, and safe physical trials; the third may be merely a behavioral hypothesis unless suitable observations are available.

The difference is not necessarily in the structural transfer grammar. It is in the surrounding machinery required to close the learning loop.

**Research question:** Can a common structural proposal kernel be reused across domains while execution, validation, and evidence interpretation remain explicitly domain-specific?

This is a hypothesis about architectural reuse, not a demonstrated universal algorithm for intelligence.

## 2. Three distinct engineering problems

| Problem | Central question | Typical output |
|---|---|---|
| Proposal generation | What method might transfer? | Candidate with structural or contextual rationale |
| Implementation | How can this candidate be realized here? | Executable artifact, proof plan, action plan, or observation protocol |
| Validation | Did the realization satisfy the stated contract? | Evidence, verdict, scope, and residual |

A proposal can be meaningful even if no executor exists. An executable artifact can be incorrect. A successful trial can be too narrow to support general reuse. These distinctions must remain visible throughout the system.

For a source method `M1` and target candidate `M2`, let `H(M1,M2)` denote the structural admission predicate defined in IBMT-005. Let `I_d(M2,c)` denote a domain-specific implementation attempt in context `c`, and `V_d` a validation procedure. Then:

```text
H(M1,M2) = true
    does not imply I_d(M2,c) exists;
I_d(M2,c) exists
    does not imply V_d accepts its result;
V_d accepts a result
    does not imply unrestricted validity of M2.
```

The last distinction is especially important for stochastic, physical, and open-world domains. A validation verdict is always attached to a contract and an evidence scope.

## 3. Subject-SOS as a shared proposal interface

The canonical method expression is:

```text
<Subject>: <StateA> <Operation> <StateB>
M = (S, A, O, B)
```

Operation is mandatory; at least one of the remaining fields must carry meaningful information in a well-formed partial record. A partial record is not automatically an executable specification. Unknown, unspecified, and explicitly unconstrained fields must remain distinct.

For the initial hierarchical MVP, a fully resolved candidate preserves the canonical operation identity and satisfies the directional Same/Sibling/Descendant relation on each of the other three fields:

```text
H = SameOperation(O1,O2)
    AND R_S(S1,S2)
    AND R_A(A1,A2)
    AND R_B(B1,B2)
```

Sibling means a distinct node with the same immediate parent in the selected versioned tree. Descendant means the target is a strict descendant of the source. These relations are organizational evidence, not universal semantic equivalence. Missing bindings cannot silently satisfy the predicate.

The common representation permits different domains to exchange proposal envelopes without requiring them to share physical dynamics, programming languages, or proof systems. Domain plugins resolve the additional information required for realization.

## 4. Method Learning Closure

Define a learning episode as a record of a task, source knowledge, proposal, realization attempt, evidence, verdict, and disposition. A successful closure occurs when a candidate is validated under a declared contract and archived with sufficient information for its permitted reuse.

A negative closure occurs when a candidate is falsified under a declared contract and the counterexample is preserved with its scope. This can be valuable learning even when no new positive method is acquired. An inconclusive episode may be administratively closed because its budget is exhausted, but it is not evidence of either validity or invalidity.

![Method learning closure and domain plugins](../figures/Fig-008-Method-Learning-Closure-and-Domain-Plugins.png)

*Figure 8. Proposed separation of a common method transfer kernel from domain-specific realization and validation machinery.*

```mermaid
flowchart TD
    Q[Transfer task and contract] --> K[IBMT proposal kernel]
    K --> P[Candidate and provenance]
    P --> D[Domain plugin]
    D --> I[Realization or observation plan]
    I --> E[Execution and evidence]
    E --> V[Independent validation]
    V -->|Accepted within scope| A[Validated method archive]
    V -->|Counterexample| R[Residual and falsification archive]
    V -->|Insufficient evidence| U[Unresolved episode]
    A --> L[Structural relay and operator learning]
    R --> L
    L --> K
```

The loop does not require every episode to succeed. It requires honest classification, traceable evidence, and a mechanism for subsequent learning. Repeated execution without retention of evidence or reusable knowledge is not sufficient for the intended structural learning architecture.

## 5. Closure Readiness: a five-dimensional profile

Closure Readiness is a proposed diagnostic profile for a particular task, domain, environment, and available resource budget. It is not a permanent rating of an entire domain.

| Dimension | Question | Evidence of readiness |
|---|---|---|
| Expressibility (E) | Can the relevant subject, states, operation, and contract be represented? | Resolved identifiers, explicit assumptions and semantics |
| Transferability (T) | Can a bounded, meaningful candidate be generated? | Source method, relation evidence or contextual rationale |
| Executability (X) | Can the candidate be realized or observed? | Available executor, proof checker, simulator, or protocol |
| Verifiability (V) | Can success and failure be distinguished? | Oracle, formal checker, calibrated measurements, or review criteria |
| Relayability (R) | Can evidence and learned knowledge be reused? | Versioned artifacts, scope, provenance, residual and replay instructions |

Represent the profile as `CR(task, environment, budget) = (E,T,X,V,R)`. For an initial MVP, each component may take one of `ready`, `partial`, `blocked`, or `unknown`, accompanied by an explanation. No weighted aggregate is required. A high value in expressibility cannot compensate for a missing validation oracle.

A useful distinction is between *proposal readiness* (E and T), *trial readiness* (X plus safety and resource gates), and *learning closure readiness* (all dimensions sufficiently supported for the declared scope). This diagnostic is intended to localize bottlenecks rather than to rank intelligence.

## 6. Common kernel and domain plugins

The universal-kernel hypothesis states that a sufficiently compact structural transfer interface can be reused across multiple domains without embedding all domain knowledge in the kernel. The domain plugin is responsible for translating candidate semantics into the local execution and evidence environment.

| Common kernel responsibilities | Domain plugin responsibilities |
|---|---|
| Subject-SOS record handling | Local type and state resolution |
| Hierarchical relation evaluation | Preconditions and feasibility checks |
| Bounded candidate generation | Realization, planning, or observation |
| SI–LLM provenance preservation | Execution controls and safety limits |
| Candidate identity and routing | Domain-specific evidence interpretation |
| Generic episode and residual storage | Oracle selection and scope declaration |

The native method record remains separate from organizational projections. A domain plugin may contribute new evidence to a differential tree, but it must not silently rewrite a canonical identity or change the result of the original SI admission calculation.

### 6.1 Minimal proposed interface

```text
resolve(candidate, task, environment) -> ResolvedCandidate | Residual
check_preconditions(resolved, contract) -> GateReport
realize(resolved, budget) -> Artifact | Plan | Residual
execute(artifact_or_plan, controls) -> ObservationBundle
validate(observations, contract, oracle) -> ScopedVerdict
package_relay(episode) -> EvidenceBearingRecord
```

These are conceptual interfaces, not a released API. Execution may be delegated to a human, simulator, proof checker, or controlled runtime. A plugin may refuse execution without rejecting the structural candidate itself.

### 6.2 Independence of validation

A generator should not be the sole authority for judging its own output. In software, independent tests and reference implementations are useful; in formal reasoning, a trusted proof checker can verify a derivation; in robotics, measured outcomes and safety monitors can provide separate evidence. Independence here concerns the evidence pathway and does not guarantee statistical independence or eliminate shared assumptions.

## 7. A minimal evidence contract

A closure record should contain at least:

```yaml
episode_id: episode-example-001
source_method_id: method-source-v1
candidate_id: candidate-target-v1
proposal_origin: SI
operation_id: lower-bound-search-v1
contract_id: timestamp-lower-bound-v1
organization_snapshot: trees-v1
plugin_version: digital-search-v1
realization_ref: null
execution_status: not_run
validation_status: untested
evidence_refs: []
validity_scope: null
residuals: []
resource_usage: null
```

This is an illustrative unexecuted record, not experimental evidence. A positive verdict requires actual evidence references and a declared validity scope. A negative verdict requires a counterexample or a demonstrated contract violation. Failure to obtain an executor, timeout, ambiguous observations, and exhausted budgets should be separately recorded.

A useful state progression is `Raw Candidate → Formal Transfer Proposal → Tested Proposal → Validated Method / Falsified Proposal / Inconclusive`. Hybrid candidates that bypass SI hierarchy admission retain their distinct provenance and shared task/operation contract. A test result must never retroactively manufacture a structural relation that did not exist in the recorded tree snapshot.

## 8. Digital computation: a minimal closed world

Consider transferring a lower-bound binary search method from sorted integer sequences to sorted timestamp sequences. Preserve the operation contract: return the first index whose element is not less than the query, or the sequence length if no such index exists.

The domain plugin resolves timestamp representation and ordering, checks the sortedness assumption, realizes the method with a suitable comparator, and compares its output against an independent linear-scan oracle. Test cases should include empty sequences, duplicates, queries outside the range, equal instants with different representations, and inconsistent comparators. Unsorted inputs should be rejected or handled by a separately declared contract, not treated as ordinary valid inputs.

This domain offers strong closure readiness when the ordering semantics are explicit. It also reveals a crucial limitation: applying an already generic binary search implementation to a new type may be ordinary parameterization rather than discovery of a new method. The experiment must distinguish exact reuse, adaptation of an implementation, discovery of a previously unstored transfer, and acquisition of a reusable transfer operator.

The goal is not to outperform established binary search algorithms. It is to test whether a structural learning system can generate, verify, retain, and subsequently reuse useful adaptations.

## 9. AI Coding: method transfer as executable engineering

AI Coding supplies a practical environment in which a method can be expressed as code, tested, revised, and archived. A transfer might adapt a validation routine from one data format to another, preserve an algorithm while changing its data representation, or reuse a testing strategy across related modules.

A plugin should capture the source and target contracts, dependencies, runtime versions, generated patch, test suite, execution logs, and regression results. Generated code is an artifact, not evidence of correctness. Passing a finite test suite establishes only the tested scope unless additional formal guarantees exist.

The IBMT loop can be connected to DGML-IFL: question and task slicing, candidate generation, engineering realization, validation, and iterative falsification. A TaskGraph describes what needs to be achieved; an ActionGraph describes concrete steps, dependencies, and execution controls. Their separation prevents a high-level method analogy from being mistaken for an implementation plan.

For the MVP, use small isolated programs with deterministic inputs, resource limits, no external side effects, and independently authored tests. Later work may investigate integration, security, and regression constraints in larger systems.

## 10. Formal reasoning: a potentially strong closure domain

Formal reasoning should not be classified as intrinsically less implementable than digital computation. A proof assistant or decidable finite problem may offer unusually strong verification. The difficulty lies in translating informal statements into precise propositions, finding suitable lemmas, and generating proof terms or tactics.

For example, a proof by induction over one recursively defined sequence may suggest a related induction strategy for another. The operation identity must be declared at a consistent level: an induction tactic is not the same as an arbitrary complete proof. A proof checker can accept or reject a proposed derivation relative to a specified logic and assumptions.

A failed tactic search does not prove that a theorem is false. A verified proof does not validate an inaccurate formalization of the intended real-world question. The plugin must preserve both the formal statement and the mapping from the original task to that statement.

This domain is therefore an attractive second digital test bed, especially for investigating the distinction between method generation, method realization, and strong validation.

## 11. Robotics: from method to action

A grasp transfer between two objects may preserve a high-level operation such as `grasp`, but the target object can differ in mass, friction, compliance, geometry, pose uncertainty, and accessibility. A sibling relation in a shape tree does not guarantee feasibility.

The robotics plugin must distinguish the method-level intention from the action-level implementation. It may use perception, grasp planning, kinematics, force limits, collision checking, and feedback control to produce a feasible action plan. A simulation can provide preliminary evidence, but simulation success does not establish real-world safety or reliability.

A staged closure path is:

1. Validate representation and task constraints.
2. Generate a bounded grasp proposal.
3. Check feasibility in a controlled simulator.
4. Evaluate uncertainty and safety gates.
5. If authorized and safe, conduct supervised physical trials.
6. Record measured outcomes, failure modes, and the environment scope.

A simulation-only experiment should be labeled as such. Physical execution is not required to test the proposal interface, but it is required for claims about actual physical performance. The initial IBMT MVP does not require a robot or autonomous physical experimentation.

## 12. Digital biomimetics: discovery source versus execution domain

Animal behavior provides inspiration for imitation, transfer, adaptation, and the accumulation of behavioral capabilities. A cat jumping from one surface to another suggests a compact Subject-SOS description and a family of related tasks. The relevant transfer constraints might include gap distance, height, landing stability, and the animal's capabilities.

However, this description is an engineering abstraction. It does not establish that cats internally use differential trees, CCC, MDT, or the IBMT algorithm. Nor does it justify experimenting on animals merely to validate a software hypothesis.

Digital biomimetics can proceed by extracting a structural idea from observed behavior, representing it in a digital model, and testing the computational consequences. A simulated jumping example validates properties of the simulation and algorithm, not biological cognition. Biological claims require independent empirical evidence and appropriate ethical methods.

This separation makes biomimetics a potentially rich source of method-learning ideas without making comprehensive biological modeling a prerequisite for initial engineering progress.

## 13. Everyday activities and open-world boundaries

Everyday activities often contain tacit social constraints, changing goals, incomplete observations, and subjective success criteria. A method for organizing one meeting may transfer to another, yet differences in authority, participant preferences, or urgency can invalidate the adaptation.

The same proposal kernel may still be useful, but closure can require human judgment. A human-in-the-loop plugin can ask for missing constraints, present alternatives, obtain authorization, and collect feedback. Such feedback should be attributed to its evaluator and context rather than treated as universal ground truth.

Open-world uncertainty is not an excuse to abandon structured learning. It is a reason to declare narrower contracts, distinguish subjective and objective evidence, and preserve unresolved residuals. Some episodes will remain open because no reliable or ethically acceptable test is available.

## 14. Comparative domain profile

The following profiles are illustrative design assessments, not measured results. They assume a small controlled task in each domain and can change substantially with available tooling.

| Task | E | T | X | V | R | Principal bottleneck |
|---|---|---|---|---|---|---|
| Binary search adaptation | Ready | Ready | Ready | Ready | Ready | Comparator contract and novelty of adaptation |
| Small AI Coding patch | Ready | Ready | Ready | Partial | Ready | Test completeness and regression risk |
| Formal proof tactic transfer | Ready | Partial | Partial | Ready | Ready | Formalization and proof search |
| Simulated robotic grasp | Ready | Partial | Ready | Partial | Ready | Model fidelity and physical feasibility |
| Observed cat jumping | Partial | Partial | Partial | Partial | Partial | Biological state access and observation scope |
| Everyday social procedure | Partial | Partial | Partial | Partial | Partial | Context, subjective goals, authorization |

A ready verifier in formal reasoning means a checker is available for a well-formed proof, not that a proof can always be found. A ready executor in simulation does not imply a ready physical executor. Profiles should be recomputed for each actual experiment rather than copied as domain-wide scores.

## 15. Residual localization and structural relay

Closure failures should be routed to the smallest defensible source of uncertainty. A missing type mapping belongs to representation; a missing source relation may belong to organization; a candidate that cannot be realized may expose an implementation constraint; a counterexample may reveal a compatibility condition; and an ambiguous oracle may expose a validation problem.

| Residual | Example | Possible relay target |
|---|---|---|
| Representation | Timestamp timezone semantics missing | Subject-SOS schema or domain plugin |
| Organization | Useful transfer absent from existing trees | Method-relevant perspective discovery |
| Compatibility | Shape similarity but incompatible friction | CCC condition or contextual gate |
| Realization | No available proof tactic or controller | Method planning and execution plugin |
| Evidence | Conflicting measurements | Validation contract and evidence collection |
| Reuse | Adaptation works once but cannot generalize | MDT or transfer-operator hypothesis |

A residual is not automatically a new structural operator. As discussed in IBMT-007, promotion into a persistent CCC/MDT structure should require evidence of recurrence, a scoped applicability contract, counterexamples, and held-out reuse value. The episode archive must retain failed and inconclusive attempts to reduce survivorship bias.

## 16. Heterogeneous SI–LLM support at domain boundaries

The SI plane provides explicit hierarchical admission and traceable constraints. The LLM plane can independently propose methods under the same task and fixed-operation contract, suggest missing contextual factors, and assist with realization. These are distinct roles and should be logged separately.

A candidate generated independently by an LLM may enter a hybrid validation queue even if the existing SI trees cannot admit it. It does not thereby become an SI-admitted proposal. Agreement between planes is not proof; disagreement is a possible localization signal, not necessarily a defect in either plane.

Domain-specific validation remains authoritative for the declared contract. In particular, a plausible natural-language explanation cannot substitute for an executable test, proof checker, calibrated observation, or authorized human evaluation when one is required.

## 17. MVP implementation and experimental roadmap

The first experiment should prioritize a small, reproducible closure rather than broad domain coverage.

| Phase | Deliverable | Exit condition |
|---|---|---|
| 0 | Schema, tree, and admission conformance | Deterministic fixtures pass; missingness and direction handled correctly |
| 1 | Pure SI proposal kernel | Bounded candidate generation with provenance and explicit budgets |
| 2 | Digital computation plugin | Independent oracle, reproducible positive and negative episodes |
| 3 | Second digital plugin | Same kernel interface reused for code adaptation or formal reasoning |
| 4 | Hybrid proposal comparison | Matched budgets and independent candidate generation |
| 5 | Transfer operator experiment | Held-out tasks test whether learned operators improve later learning |
| 6 | Optional embodied extension | Simulator evidence first; physical claims require separate safe validation |

Suggested measurements include proposal admission rate, valid unique candidates per budget, realization success rate, decisive validation rate, positive and negative closure rates, unresolved residual rate, execution cost, replay success, and held-out transfer-operator benefit. Report denominators explicitly: a high acceptance rate among tested candidates may hide many untested or unrealizable proposals.

Use exact imitation, unconstrained substitution, pure SI, LLM-only, SI with LLM contextual evaluation, and independent SI–LLM fusion as relevant baselines. Compare matched task sets, source knowledge access, and resource budgets. Separate candidate-generation performance from downstream realization and verification performance.

## 18. Testable hypotheses and falsification conditions

| ID | Hypothesis | Evidence against the hypothesis |
|---|---|---|
| CL-H1 | A common Subject-SOS transfer interface supports multiple digital domains. | Each new domain requires incompatible changes to the core admission semantics. |
| CL-H2 | Closure Readiness profiles localize practical bottlenecks. | Profiles fail to predict or explain blocked stages better than a simple task checklist. |
| CL-H3 | Separating proposal, realization, and validation improves failure attribution. | Comparable experiments show no improvement in diagnostic accuracy or replayability. |
| CL-H4 | Controlled digital tasks enable relatively inexpensive decisive closure. | Under declared budgets and comparable tasks, digital closure remains prohibitively costly or unreliable. |
| CL-H5 | Evidence-bearing residuals support reusable structural learning. | Held-out tasks show no benefit from residual-derived operators compared with method-only archives. |

These local hypotheses complement the repository-wide research registry. They are proposed tests, not reported findings. CL-H4 requires carefully scoped comparisons; it cannot establish a universal ordering of digital and physical domains.

## 19. Open boundaries and research limitations

The common kernel may prove too weak for tasks whose operation identity changes during adaptation. Domain plugins may become so complex that they absorb most of the method intelligence. Formalization and oracle construction may dominate the cost even in digital environments. Human feedback can be inconsistent. Simulators can conceal important physical residuals. A learned transfer operator may overfit its original method cluster.

These possibilities are central research questions, not details to be hidden by a broad architectural claim. The initial MVP deliberately excludes operation transfer, unrestricted method composition, automatic perspective proliferation, autonomous physical trials, and claims of general intelligence. It also does not require a complete world model.

The strategic proposition is narrower: local method-learning progress may be possible where states, operations, execution, and validation can be made sufficiently explicit. Whether such progress generalizes into growing intelligence must be tested independently.

## 20. Relationship to the IBMT research program

- [IBMT-003 — Subject-SOS Method Representation](IBMT-003-Subject-SOS-Method-Representation.md): shared method semantics.
- [IBMT-005 — Hierarchical Method Transfer MVP Algorithm](IBMT-005-Hierarchical-Method-Transfer-MVP-Algorithm.md): structural admission and bounded generation.
- [IBMT-006 — Heterogeneous SI–LLM Dual-Plane Method Transfer](IBMT-006-Heterogeneous-SI-LLM-Dual-Plane-Method-Transfer.md): independent proposal pathways.
- [IBMT-007 — Growing Transfer Intelligence](IBMT-007-Growing-Transfer-Intelligence-CCC-and-MDT.md): evidence-driven operator growth.
- [IBMT-009 — Digital-First Method Learning Hypothesis](IBMT-009-Digital-First-Method-Learning-Hypothesis.md): strategic implications of closure readiness.
- [SPEC-005 — Execution, Validation and Evidence Contract](../specs/SPEC-005-Execution-Validation-and-Evidence-Contract.md): planned normative interface.
- [EX-002 — Binary Search Method Transfer Lab](../examples/EX-002-Binary-Search-Method-Transfer-Lab.md), [EX-003 — AI Coding Lab](../examples/EX-003-AI-Coding-and-Executable-Method-Learning-Lab.md), [EX-004 — Formal Reasoning Lab](../examples/EX-004-Formal-Reasoning-and-Proof-Method-Transfer-Lab.md), and [EX-005 — Robotic Grasping](../examples/EX-005-Robotic-Grasping-and-Action-Transfer.md): planned domain investigations.
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md): experimental sequencing and acceptance criteria.

Relative links follow the planned repository layout; some referenced assets may not yet exist. Related research areas include analogical reasoning, case-based reasoning, program synthesis, proof automation, robot learning, and meta-learning. A systematic literature comparison is deferred to the repository's related-work document; no novelty or performance superiority is asserted here.

## 21. Conclusion

Method transfer is not synonymous with method learning. A plausible proposal must be realized, evaluated, and retained with a defensible evidence scope before it becomes reusable validated method knowledge. A failed proposal may also contribute to learning when its counterexample and residual are preserved.

A shared structural kernel and domain-specific plugins offer a testable way to separate reusable proposal intelligence from the particular demands of execution and verification. The five-dimensional Closure Readiness profile provides a practical means of locating the next engineering bottleneck without assuming that every domain must be solved simultaneously.

**The initial breakthrough in method learning need not wait for a complete understanding of the physical world. It may emerge in a sufficiently controllable, executable, and verifiable digital environment.**

The objective is not merely to close individual tasks, but to investigate whether closed learning episodes can accumulate into validated ways of discovering, transferring, and validating further methods. This is the bridge from method transfer to growing method intelligence.

---

*Research status: conceptual architecture and proposed validation plan. No implementation, empirical result, biological mechanism, or assigned DOI is claimed by this paper.*
