# IBMT-010 — From Method Transfer to Growing Method Intelligence

**Subtitle:** From Validated Transfer Episodes to the Evolution of Method-Learning Capability  
**Research program:** Imitation-Based Method Transfer (IBMT)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Initiated:** 2026-11-26  
**Research Project:** No. 100  
**Status:** Specification-first research proposal; empirical validation pending  
**License:** Apache-2.0 (repository policy)

## Abstract

Imitation-Based Method Transfer (IBMT) investigates whether intelligence can grow from relatively elementary imitation through controlled relaxation of equivalence constraints, hierarchical method transfer, and the accumulation of validated transfer experience. This concluding paper integrates the preceding nine papers into a research architecture for growing method intelligence. Its central distinction is between accumulating methods, accumulating reusable operators for discovering methods, and improving the capability to learn such operators. Subject-SOS provides a common method representation; hierarchical differential trees provide explicit organizational relations; a fixed-operation kernel supplies bounded structural proposals; heterogeneous SI–LLM discovery extends the candidate space; domain-specific execution and independent validation close the learning loop. Successful and unsuccessful transfer episodes can subsequently support candidate CCC coordination structures, MDT differential organizations, and reusable transfer operators. The paper proposes an evidence-governed growth loop, resource-matched experiments, and a digital-first implementation roadmap. These are research hypotheses and engineering proposals, not demonstrated results or claims of general intelligence.

**Keywords:** method learning, imitation, hierarchical transfer, structural intelligence, CCC, MDT, residual localization, structural relay, digital-first intelligence, meta-learning

## 1. Research declaration

> Intelligence does not necessarily need to begin with advanced method generation. It may begin with imitation, proceed through controlled relaxation of equivalence constraints, accumulate validated transfer experiences, and gradually transform these experiences into reusable operators for further method learning.
>
> Method learning need not wait for a complete understanding of the physical world. Its initial breakthroughs may emerge within controllable, executable, and verifiable digital environments.
>
> The long-term objective is not merely to accumulate more methods, but to develop structural mechanisms through which the ability to discover, generate, validate, and transfer methods can itself grow.

This declaration defines a direction of investigation, not a universal developmental law. Biological imitation motivates the research without establishing that the proposed digital mechanisms reproduce animal cognition. The engineering objective is to construct a small, inspectable system whose improvements can be attributed to specific changes in its method-learning organization.

## 2. The transition from answers to discovery capability

A method library answers a question by retrieving or adapting prior knowledge. A transfer system can generate candidates not explicitly stored in that library. A growing method-learning system can additionally revise the mechanisms by which future candidates are generated and investigated.

| Level | Learning object | Evidence of progress |
|---|---|---|
| L1 — Method learning | A method applicable to a specified task | Independent execution or proof under declared conditions |
| L2 — Transfer operator learning | A reusable transformation or search policy | Successful reuse on previously unseen transfer tasks |
| L3 — Growing method intelligence | The organization and policy for discovering, testing and revising operators | Sustained improvement across successive held-out task batches under controlled resources |

These levels are analytical distinctions rather than a mandatory biological sequence. L2 does not automatically imply L3: a manually supplied operator may improve performance without demonstrating that the system can discover operators. Likewise, an expanding library may improve retrieval without improving the underlying discovery policy.

## 3. Integrated architecture

![From method transfer to intelligence evolution](../figures/Fig-010-From-Method-Transfer-to-Intelligence-Evolution.png)

*Figure 10. Proposed architecture. The figure is a planned repository asset; its path does not imply that it has already been produced.*

```mermaid
flowchart TD
    Q[Transfer task and constraints] --> S[Subject-SOS representation]
    S --> H[Hierarchical SI proposal plane]
    S --> L[Independent LLM proposal plane]
    H --> F[Candidate fusion and provenance]
    L --> F
    F --> X[Domain execution and independent validation]
    X --> E[Transfer episode archive]
    E --> R[Residual localization and operator discovery]
    R --> C[Candidate CCC / MDT / transfer operator]
    C --> V[Held-out operator validation]
    V -->|Promote| G[Versioned active organization]
    V -->|Reject or defer| E
    G --> H
    G --> Q
```

The feedback edge is the central research object. It is not an unrestricted permission for the system to rewrite its own rules. Proposed structural changes must pass conformance checks, independent validation and versioned promotion before affecting subsequent tasks. The validation boundary remains outside the candidate generator's authority.

## 4. A minimal formal foundation

Let a method be represented by `M = (S, A, O, B)`, where S is Subject, A is the initial state, O is Operation and B is the resulting state. Operation is mandatory; partial knowledge may contain at least one meaningful constraint among the remaining fields. Partial records are not automatically executable methods. Unknown, unspecified and unconstrained values have distinct semantics.

For a fully bound source and target, the first-generation structural admission predicate is:

```
H(M1, M2) = SameOperation(O1, O2)
            AND R_S(S1, S2)
            AND R_A(A1, A2)
            AND R_B(B1, B2)
```

Within a declared, versioned tree T:

```
R_T(x, y) = Same(x, y) OR Sibling_T(x, y) OR Descendant_T(x, y)
```

Same denotes canonical identity in the MVP. Sibling denotes distinct nodes sharing an immediate parent. Descendant is directional: the target y is a strict descendant of source x. Missing fields do not satisfy the predicate by default. Operation identity includes its declared semantic contract; matching names alone are insufficient.

All unchanged fields constitute the imitation case. A structurally admitted candidate with at least one changed field is a nontrivial hierarchical transfer proposal. Neither condition proves applicability. Cross-dimensional constraints, implementation requirements and environmental conditions can still invalidate a proposal. IBMT-005 and SPEC-003 govern the precise kernel; this paper does not expand its grammar.

## 5. Native knowledge and organizational growth

Native method records preserve the knowledge, context and evidence associated with actual methods. Organizational planes supply alternative ways to find and relate those records. Four initial differential trees project Subject, StateA, Operation and StateB. Method lineage, recording derivation and ancestry of methods, is distinct from the field hierarchies.

This separation permits changes in organizational structure without silently rewriting historical method knowledge. A new perspective may reveal a useful grouping among records already present. A corrected hierarchy may invalidate an earlier structural admission without invalidating a separately established execution result. Conversely, a failed execution may reveal a missing compatibility condition without disproving the taxonomic relationship.

The objective is not to maximize the number of trees. It is to maintain organizations whose marginal discovery value justifies construction, maintenance and search costs. Persistent perspectives are reusable structures; on-demand perspectives address current tasks; emerging perspectives are candidates for promotion after repeated evidence and held-out evaluation.

## 6. Heterogeneous discovery without circular confirmation

The SI plane generates structurally admissible proposals using explicit relations. The independent LLM plane receives the same task and fixed-operation constraint without seeing SI proposals before producing its own. A separate contextual evaluator may subsequently inspect candidates and identify compatibility concerns.

Let P_S and P_L denote canonicalized candidate sets. Their intersection records agreement; their differences expose distinct discovery paths. Neither agreement nor disagreement establishes correctness. Candidate identity must include relevant contracts and context rather than textual resemblance alone.

An LLM-only proposal that fails the SI predicate can enter a separate hybrid validation queue if it satisfies the shared task and representation contract. It must not be relabeled as an SI-admitted proposal. A validated LLM-only candidate may motivate a new perspective or an operator, but its promotion requires evidence beyond the original task.

Independent generation is procedural independence, not statistical independence. Shared training data, source knowledge and task framing can produce correlated errors. Execution, proof or another appropriate independent oracle is required to establish the declared result.

## 7. Transfer episodes as the learning unit

A transfer episode is more informative than a successful answer alone. It preserves the path from source knowledge through candidate generation, implementation, validation and residual localization.

A minimal episode contains:

- Task identifier, domain, context, constraints and budget.
- Source and target method bindings, operation contract and tree versions.
- Generator provenance, candidate identity and structural relation witnesses.
- Implementation artifact or action plan, execution environment and validation oracle.
- Outcome, counterexamples, resource consumption and unresolved residuals.
- Links to any proposed structural changes and their later evaluation.

A validated method is scoped to the conditions actually tested or proved. A falsified proposal is rejected under its documented conditions; it is not necessarily invalid in every context. Inconclusive outcomes remain unresolved. Timeouts, missing dependencies and insufficient evidence must not be converted into semantic falsifications.

Negative episodes can provide particularly useful localization evidence: they identify which otherwise plausible transformations fail, under what conditions, and where a future search policy should investigate.

## 8. From episodes to CCC and MDT structures

IBMT uses CCC and MDT as existing SI structural concepts, with local engineering interfaces rather than new universal definitions. CCC-like structures organize coordination and dependencies among conditions. MDT-like structures organize method-relevant differences and hierarchical localization across perspectives.

For example, a family of search methods may transfer across ordered data types. The recurring compatibility condition is not simply that the types are siblings. It is that the ordering used to construct the collection agrees with the comparison used during search. A candidate CCC structure can express that dependency. An MDT organization can distinguish total-order domains, partial-order domains and cases requiring explicit treatment of exceptional values.

These structures are hypotheses extracted from episodes. The system must distinguish a coincidental pattern from a reusable condition. Counterexamples, alternative explanations, and held-out tasks are essential. A useful CCC or MDT structure may reduce candidate count, improve localization, or enable proposals previously missed; each claimed benefit needs separate measurement.

## 9. Transfer operators as first-class intelligence objects

A transfer operator is a reusable rule or policy for proposing, adapting or investigating methods. It is not necessarily an executable domain operation. The fixed domain Operation O remains unchanged in the initial IBMT kernel; a transfer operator acts at the method-learning level.

A candidate operator record may have the following illustrative shape:

```yaml
operator_id: TO-ORDER-001
version: 0.1.0
status: candidate
scope: ordered-sequence-search
source_pattern: validated binary-search method
transformation: bind a compatible comparator and target element domain
preconditions:
  - sequence sorted under the bound comparator
  - comparator satisfies the declared ordering contract
  - target search semantics explicitly specified
outputs: [candidate_method, required_validation_obligations]
exclusions: [unsupported partial orders, unspecified exceptional-value behavior]
evidence_refs: []
validation_status: not_run
```

This record is illustrative, not a normative schema or evidence of a discovered operator. A candidate can be supplied manually for early conformance experiments. Later experiments must test whether episode analysis can discover comparable operators without receiving their final form in advance.

## 10. Evidence-governed growth loop

Let K_t denote native method knowledge, D_t the active differential organizations, C_t coordination structures, U_t validated transfer operators, and E_t the episode archive at stage t. Define the learning state as `Z_t = (K_t, D_t, C_t, U_t, E_t)`.

A task batch produces episodes through the current discovery policy. A structural learning process proposes a delta to the organization or operator library. Promotion is conditional on evidence:

```
Z_t -> transfer tasks -> episodes -> candidate structural delta
    -> conformance -> held-out validation -> promotion or rejection
    -> Z_(t+1)
```

The update is not assumed to be monotonic in performance. A larger organization may be slower, overfit prior tasks or suppress useful exploration. Reversible changes and regression testing are therefore essential. CDE provides a relevant conceptual connection for versioned, constrained delta evolution; implementing a full CDE engine is not a prerequisite for IBMT's initial experiment.

```text
for batch in chronological_training_batches:
    episodes = solve_and_validate(batch, active_state, fixed_budget)
    archive.append(episodes)
    deltas = propose_structural_changes(archive, active_state)
    for delta in bounded(deltas):
        if not conforms(delta):
            record_rejection(delta)
            continue
        trial_state = apply_reversibly(active_state, delta)
        evidence = evaluate_on_development_tasks(trial_state, active_state)
        if meets_predeclared_promotion_rule(evidence):
            active_state = version_and_promote(trial_state)
        else:
            record_rejection_or_defer(delta, evidence)
    measure_on_sequestered_evaluation_tasks(active_state)
```

Development tasks used for promotion must be distinct from the sequestered evaluation tasks used to measure growth. Repeated exposure to a benchmark can turn it into training data; new evaluation batches and explicit access controls are necessary.

## 11. Residual localization and structural relay

A residual is a localized discrepancy, missing condition or unresolved capability relative to a declared expectation. Residuals are not merely failed scores. They should identify a plausible locus of investigation and preserve uncertainty.

| Observed residual | Candidate localization | Possible relay |
|---|---|---|
| Valid target missed by SI | Missing hierarchy, perspective or search policy | New relation or perspective proposal |
| SI-admitted candidate fails | Cross-field compatibility or implementation contract | CCC condition or corrected operator |
| LLM candidate cannot execute | Representation or domain adapter gap | Domain plugin improvement |
| Reusable operator fails on new family | Scope too broad or missing exception | Operator refinement or retirement |
| No measurable growth | Weak operator discovery, poor benchmark or excessive overhead | Experimental redesign and explicit open question |

Structural relay transfers inspectable artifacts: evidence, method records, counterexamples, operator candidates, versions and open questions. A persuasive explanation alone is not a validated relay. The receiving system must be able to reconstruct the claim and its supporting conditions.

## 12. Method-learning closure and domain boundaries

The common kernel generates proposals. Domain plugins bind executable semantics, implementation constraints and validation procedures. Closure readiness is diagnosed through expressibility, transferability, executability, verifiability and relayability. These dimensions are not combined into an arbitrary universal score in the MVP.

A digital computation plugin can compare results with a reference implementation. An AI Coding plugin can execute isolated tests and inspect contracts. A formal reasoning plugin can check proof objects with a trusted checker. A robotic plugin must additionally account for perception, dynamics, actuation, safety and sim-to-real discrepancies. A biological observation can motivate a method representation without providing a controlled validation environment.

The common kernel is a hypothesis about reusable structural machinery, not a claim that all domains share the same semantics or that all method knowledge is reducible to four fields. Domain-specific knowledge remains indispensable.

## 13. Digital-first as an order of investigation

Digital environments permit controlled inputs, reproducible execution and comparatively inexpensive counterexamples. These properties make them promising early laboratories for method learning. They do not guarantee meaningful tasks, correct specifications or valid oracles.

The recommended sequence is to establish a bounded transfer kernel, close the loop in one digital domain, test reusable operator growth, then investigate additional domains. This is digital-first, not digital-only. Success in software or formal reasoning would support a local claim about those environments; transfer to embodied intelligence would require additional evidence.

For a resource-constrained human–AI research collaboration, the digital-first strategy avoids making complete world modeling, consciousness or AGI prerequisites for a tractable experiment. It also avoids claiming that a small digital success resolves those larger questions.

## 14. Worked research scenario: ordered search

Begin with a validated binary-search method on sorted integers. Supply a small manually constructed hierarchy of ordered element domains and explicit operation contracts. Ask the system to propose methods for sorted timestamps, strings and floating-point values.

A structural proposal may pass for all three domains. Execution can reveal that lexical ordering differs from numeric interpretation, that timestamp normalization matters, or that NaN violates the expected ordering behavior. Duplicates and empty sequences expose additional contract distinctions. A successful method must specify whether it returns any matching index, the first matching index, or an insertion position.

The resulting episodes may support an operator that binds the comparator, verifies sortedness under the same comparator and preserves search-result semantics. Test that operator on a new domain family not used to construct it, such as records ordered by a composite key. Compare with ordinary generic binary-search reuse, a fixed hierarchy and an LLM-only proposal system.

If the operator merely reinstates a known generic programming abstraction, record that fact. The research question is whether the learning process discovers and reuses a useful abstraction under controlled conditions, not whether binary search itself is novel. A successful demonstration would establish only the measured local capability.

## 15. Measuring growing method intelligence

Define an evaluation task as solved when an independently validated method satisfies its declared task contract. Report coverage, validated novel-to-library proposals, candidate precision, execution attempts, wall time, token usage, human intervention and organization maintenance cost. Novel-to-library does not mean novel to science or absent from LLM training data.

For a held-out batch B and a fixed resource envelope b, let `V(Z, B, b)` denote the fraction of tasks solved by state Z. An illustrative growth contrast is:

```
Delta_growth = V(Z_growing, B, b) - V(Z_frozen, B, b)
```

The comparison should match accessible native knowledge and validation resources when isolating operator growth. Report the cost of discovering and maintaining operators separately, and also evaluate cumulative cost over multiple batches. A positive contrast on one batch is insufficient to establish sustained growth. Report variation across task families and repeated runs, failures and confidence intervals where sample sizes support them.

A local breakthrough is a predeclared, practically meaningful improvement in held-out method discovery or validation efficiency attributable to learned structural operators, rather than additional stored answers, larger budgets or hidden human intervention. Thresholds must be selected before evaluation, not after inspecting results.

## 16. Experimental design and falsification

Use a staged comparison rather than implementing every variant simultaneously.

| Arm | Mechanism | Primary question |
|---|---|---|
| A | Exact imitation/retrieval | What can unchanged knowledge solve? |
| B | Unconstrained bounded substitution | Do hierarchies improve candidate efficiency? |
| C | Fixed hierarchical SI | What does the pure kernel contribute? |
| D | Independent LLM | What does implicit method intelligence contribute? |
| E | SI with LLM evaluator | Does contextual evaluation improve selection? |
| F | Independent SI–LLM fusion | Does complementary discovery improve coverage? |
| G | Fusion or SI with learned operators | Does structural growth improve later discovery? |

For G, use a matched frozen counterpart with the same generator architecture, knowledge access and evaluation budget. Keep task splits, model versions, prompts, random seeds where available, and stopping rules documented. Include strong conventional baselines appropriate to the domain, including generic programming or existing proof tactics. No single comparison establishes superiority over all method-learning approaches.

The following outcomes would weaken the proposed research thesis: no improvement over retrieval or substitution; hierarchy maintenance costs exceeding search savings; hybrid candidates adding no independently validated coverage; learned operators failing on unseen families; or apparent growth disappearing after matching resources and knowledge. Preserve these outcomes as first-class research results.

## 17. Integration with the broader SI research program

IBMT is a bounded proposal-generation and learning research module, not a replacement for the larger architecture.

| Research direction | Proposed interface with IBMT |
|---|---|
| MET | Method objects, method learning and directional transfer |
| DGML-IFL | Dynamic method-learning loop, iterative falsification and localization |
| Six-Brain-Unit architecture | Knowledge, task slicing, proposal, implementation, validation and iteration interfaces |
| Generative Method Control Engineering | Bounded transformation grammars and controlled search |
| Question Servo and Method Planning | TaskGraph-to-ActionGraph planning and on-demand discovery |
| CEVI and UTN | Contextual equivalence, identity, naming and localization |
| MES-SI and Multi-Plane Organization | Alternative discovery planes and response aggregation |
| CDE | Reversible structural changes and constrained evolution |
| SIF | Integration and governance of reusable intelligence structures |

These are conceptual interfaces with the existing research program. Interoperability has not been demonstrated. The initial IBMT implementation should remain independently testable before integrating additional modules. The six Brain Units may initially be simple functions or human-assisted steps rather than autonomous agents.

## 18. Implementation roadmap

1. **Conformance:** establish Subject-SOS schema, tree relation semantics, identity and evidence records; test invalid and partial inputs.
2. **Pure SI:** implement fixed-operation admission and bounded candidate generation with deterministic traces.
3. **Digital closure:** execute the ordered-search lab using independent oracles; archive positive, negative and inconclusive episodes.
4. **Hybrid discovery:** add independent LLM proposals and contextual evaluation with separate provenance and matched budgets.
5. **Operator reuse:** introduce manually proposed operators and test held-out reuse against frozen baselines.
6. **Operator discovery:** derive candidate CCC/MDT structures and operators from episodes, validate promotion and rollback, and measure longitudinal growth.
7. **Expansion:** investigate operation transfer, composition, advanced scoring, additional digital plugins and eventually embodied domains where justified.

The immediate milestone is a small executable closed loop, not a comprehensive intelligence platform. Each stage should leave reproducible artifacts even if subsequent stages are not reached.

## 19. Governance, limits and open residuals

Growing intelligence introduces a governance problem: the mechanism being evaluated can change the future mechanism of discovery. Preserve immutable evidence, versioned policies and independent evaluation. Never allow an operator to weaken its own validation requirements merely to improve measured success. Restrict execution permissions and use isolated environments for generated code. Physical actions require domain-specific safety constraints and appropriate oversight.

Important unresolved questions include the appropriate granularity of method objects, discovery of useful perspectives without combinatorial explosion, reliable canonicalization of hybrid candidates, operator scope inference, attribution of improvements to structural learning, and the relationship between explicit operators and implicit LLM capabilities. Automatic CCC/MDT formation and general cross-domain growth remain unvalidated hypotheses.

Related research includes analogical reasoning, case-based reasoning, imitation learning, transfer learning, program synthesis, inductive programming, meta-learning and continual learning. A systematic literature review and empirical comparison are required before asserting novelty or superiority. IBMT's proposed contribution is the particular inspectable combination of bounded hierarchical transfer, heterogeneous discovery, independent validation and evidence-governed structural operator growth.

## 20. Reading map and collective learning invitation

The ten papers form a progression from thesis to representation, organization, algorithm, hybrid discovery, structural growth, closure, strategy and synthesis. The following repository-relative references are part of the planned publication structure; their existence and conformance should be checked before release.

- [Grand architecture and thesis](IBMT-001-Grand-Architecture-and-Research-Thesis.md)
- [From imitation to method transfer](IBMT-002-From-Imitation-to-Method-Transfer.md)
- [Subject-SOS representation](IBMT-003-Subject-SOS-Method-Representation.md)
- [Method clusters and differential trees](IBMT-004-Method-Clusters-and-Hierarchical-Differential-Trees.md)
- [Hierarchical MVP algorithm](IBMT-005-Hierarchical-Method-Transfer-MVP-Algorithm.md)
- [Heterogeneous SI–LLM transfer](IBMT-006-Heterogeneous-SI-LLM-Dual-Plane-Method-Transfer.md)
- [Growing transfer intelligence](IBMT-007-Growing-Transfer-Intelligence-CCC-and-MDT.md)
- [Closure and domain boundaries](IBMT-008-Method-Learning-Closure-and-Domain-Boundaries.md)
- [Digital-first hypothesis](IBMT-009-Digital-First-Method-Learning-Hypothesis.md)
- [Execution and evidence contract](../specs/SPEC-005-Execution-Validation-and-Evidence-Contract.md)
- [Transfer residual and structural relay](../specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md)
- [Binary-search lab](../examples/EX-002-Binary-Search-Method-Transfer-Lab.md)
- [Comparative hybrid lab](../examples/EX-006-SI-LLM-Dual-Plane-Comparative-Lab.md)
- [Testable hypotheses](../research/TESTABLE-HYPOTHESES.md)
- [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- [Open residuals and relay](../research/OPEN-RESIDUALS-AND-RELAY.md)

Contributors are invited to implement the smallest conformance-tested kernel, reproduce or falsify a transfer episode, propose a counterexample, compare with an existing method-learning baseline, or supply a reusable operator with evidence and declared scope. Relay contributions should preserve the original claim, the delta, the validation procedure and explicit leftovers. Negative results are welcome.

## 21. Conclusion

IBMT begins with a deliberately modest mechanism: imitation under strong equivalence constraints and hierarchical transfer under controlled relaxation. Its long-term ambition is considerably broader, but the ambition must remain connected to evidence. Method clusters and differential trees organize existing experience. Heterogeneous SI–LLM discovery exposes complementary proposals and residuals. Domain execution and independent validation distinguish plausible methods from demonstrated ones. CCC, MDT and reusable transfer operators provide candidate mechanisms for turning episodes into improved future discovery capability.

The decisive research transition is from learning methods to learning validated ways of discovering methods, and ultimately to improving the process that discovers those ways. A digital-first closed loop offers a tractable place to investigate that transition. Whether the resulting mechanisms actually grow method intelligence is the question to be tested, not a conclusion to be assumed.

As Research Project No. 100, IBMT marks a research milestone and an invitation to collective learning. Its value should ultimately be judged by reproducible implementations, useful counterexamples, independently validated transfers and evidence of improved discovery on tasks not previously encountered.

---

**Publication note:** This manuscript is a v0.1.0 research proposal. No DOI assignment, release date, completed implementation or empirical result is asserted. Planned references, figure assets and specification interfaces require repository-level verification before release.
