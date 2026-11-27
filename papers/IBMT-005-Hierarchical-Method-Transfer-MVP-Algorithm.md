# IBMT-005 — Hierarchical Method Transfer MVP Algorithm

**A Fixed-Operation Kernel for Controlled Method Proposal Generation**

| Metadata         | Value                                                               |
|------------------|---------------------------------------------------------------------|
| Research program | Imitation-Based Method Transfer (IBMT)                              |
| Research project | No. 100                                                             |
| Authors          | Sizhe Tan & GPT-Obot                                                |
| Version          | v0.1.0                                                              |
| Research date    | 2026-11-26                                                          |
| Status           | Proposed algorithm; implementation and empirical validation pending |
| License          | Apache-2.0                                                          |

## Abstract

This paper defines the core computational hypothesis of IBMT: new method proposals can be generated from accumulated method knowledge by preserving an operation contract while relaxing the equivalence constraints on its subject, initial state, and resulting state. Native Subject-SOS records are organized into bounded method clusters and contextual hierarchical differential trees. A deterministic kernel admits a target binding when each of its three variable slots is the same as, an immediate sibling of, or a descendant of the corresponding source slot. The resulting conjunction is a structural admission rule, not a proof of practical applicability. The paper specifies inputs, relation witnesses, candidate enumeration, missing-information semantics, bounded search, lifecycle transitions, complexity, counterexamples, and a minimal digital validation experiment. The kernel is intentionally independent of LLM inference, automatic ontology growth, and operation synthesis. These capabilities may later extend its discovery coverage without changing the meaning of its structural decisions. The proposed experiment investigates whether a small, auditable transfer mechanism can support a genuine method-learning closure in an executable digital environment.

**Keywords:** method transfer, imitation, Subject-SOS, hierarchical equivalence, differential trees, fixed operation, candidate generation, structural intelligence, falsification, digital-first method learning.

## 1. Research question and scope

Can a system generate a useful method proposal that is not explicitly stored in its method library, using only a small collection of validated methods and explicit hierarchical relations?

IBMT begins with imitation as a computational limiting case: preserve the operation and the relevant canonical field values. It then permits controlled substitutions along selected organizational relations. This is an abstraction inspired by animal and human method learning, not a claim about their neural implementation. See [IBMT-002](IBMT-002-From-Imitation-to-Method-Transfer.md).

The MVP is a proposal generator, not a universal problem solver. Its contribution must be evaluated separately from the executor, the validator, and the LLM. A deterministic implementation using ordinary tree indexes is sufficient to test the initial hypothesis. The kernel need not invent a new operation, discover all relevant perspectives, or establish a complete world model.

## 2. Native method representation

Following [IBMT-003](IBMT-003-Subject-SOS-Method-Representation.md), let a source method be

$$M_1=(S_1,A_1,O_1,B_1).$$

A candidate target is

$$M_2=(S_2,A_2,O_2,B_2).$$

Here S is the executing subject or capability-bearing entity, A is the initial state including relevant inputs and conditions, O is the operation, and B is the intended resulting state or output contract. These are semantic references, not necessarily individual scalar values. B describes a desired result until evidence establishes an actual outcome.

The operation is mandatory in the native schema. At least one of S, A, and B must be semantically constrained for a minimal record. However, the first complete-transfer kernel requires concrete, resolvable bindings for all three variable slots. A partial capability statement can inform retrieval but cannot alone certify a complete proposal.

The native record also carries an identifier, version, context, provenance, validation scope, and evidence references. These are metadata around the four-slot semantic core rather than additional transfer dimensions.

## 3. Fixed operation as a grammar constraint

The central restriction is

$$O_2=O_1.$$

Equality means the same canonical operation identity and declared semantic contract/version at the selected abstraction level. Identical names are insufficient. The contract describes the required interface, preconditions, postconditions, and relevant implementation restrictions.

For example, a generic comparator-based binary search may operate on integers and timestamps without changing its contract. Replacing a hard-coded integer search with a newly generalized algorithm is not automatically the same operation. Such an adaptation must be separately recorded and justified.

The operation tree remains part of the organizational model but is not traversed for substitutions in this MVP. This restriction reduces the number of degrees of freedom and isolates the contribution of hierarchical transfer. Operation replacement, composition, and synthesis are deferred to [EXT-001](../extensions/EXT-001-Beyond-Fixed-Operation-Transfer.md).

## 4. Organizational snapshot

Following [IBMT-004](IBMT-004-Method-Clusters-and-Hierarchical-Differential-Trees.md), a method cluster C has a declared common ancestor or template, operation contract, member references, perspective context, and version. The source must be an eligible validated member with evidence relevant to its stated scope. An abstract ancestor is not automatically a validated executable method.

For a fixed cluster and declared perspective context P, pin the four tree snapshots T_S, T_A, T_O, and T_B. Each tree is rooted, acyclic, and has one designated parent for every non-root node. Each node has a stable identifier and semantic definition; edges carry contextual refinement assertions. Native records are not rewritten when these indexes change.

The target bindings may refer to known field nodes that do not yet occur together in any stored method. This distinction enables proposal synthesis rather than only retrieval. The MVP does not invent new field nodes during a query. Cross-cluster expansion is disabled by default.

<figure>
<img src="../figures/Fig-005-Hierarchical-Method-Transfer-MVP.png" alt="Hierarchical method transfer MVP" />
<figcaption aria-hidden="true">Hierarchical method transfer MVP</figcaption>
</figure>

*Figure 5. Planned illustration of fixed-operation transfer, independent relation checks, AND aggregation, and proposal admission.*

## 5. Relation calculus

For a source node x and target node y in a pinned tree T, define:

- Same(x,y): x and y resolve to the same canonical node.
- Sibling(x,y): x and y are distinct non-root nodes with the same immediate parent.
- Descendant(x,y): a nonempty downward path exists from x to y.

$$R_T(x,y)=Same(x,y)\lor Sibling(x,y)\lor Descendant(x,y).$$

The direction of Descendant is source to target. A target ancestor is not admitted by this rule. Cousins sharing a distant ancestor are not siblings. A root has no sibling. Same is checked before the other relations. The union is not a mathematical equivalence relation: it is generally neither symmetric nor transitive.

Every PASS returns a witness: relation kind, source and target nodes, shared parent or downward path, perspective identifier, tree version, and supporting assertion references. Structural witnesses establish membership in the declared relation, not behavioral equivalence or empirical correctness.

A missing mapping, unavailable snapshot, or unresolved required binding must not be converted into a positive relation. A known pair outside the neighborhood returns FAIL; insufficient information returns UNRESOLVED. A malformed tree is a configuration error, not evidence against a target method.

## 6. The core admission predicate

For complete constrained bindings, define

$$H(M_1,M_2)= [O_2=O_1]\land R_{T_S}(S_1,S_2)\land R_{T_A}(A_1,A_2)\land R_{T_B}(B_1,B_2).$$

The full admission policy also checks source eligibility, schema validity, task constraints, cluster scope, and snapshot consistency. A PASS admits a FORMAL_TRANSFER_PROPOSAL under the SI policy. It does not certify the target as executable or validated.

The original initial-state-preserving form is the special case A2 = A1. Allowing A2 to vary under the same relation rule makes the three variable dimensions explicit. All three Same relations define the canonical imitation baseline. Canonical sameness may still conceal instance-level variation; validation remains necessary.

| Operation | S relation | A relation    | B relation | Structural decision                 |
|-----------|------------|---------------|------------|-------------------------------------|
| Same      | Same       | Same          | Same       | PASS (imitation)                    |
| Same      | Sibling    | Same          | Descendant | PASS                                |
| Same      | Same       | Descendant    | Sibling    | PASS                                |
| Same      | Same       | Ancestor only | Same       | FAIL                                |
| Different | Same       | Same          | Same       | FAIL                                |
| Same      | Same       | Unknown       | Same       | UNRESOLVED                          |
| Same      | FAIL       | Unknown       | Same       | FAIL, retain unresolved information |

These decisions assume valid configuration and no additional task constraint violation.

## 7. Inputs and outputs

A query contains a task identifier, target slot requirements or finite binding domains, operation contract, cluster and snapshot references, source-selection policy, candidate budget, and work budget. A task may explicitly leave a slot unconstrained for retrieval; this does not eliminate the requirement to resolve the slot before complete proposal admission.

The output includes admitted proposals, unresolved candidates, rejected-candidate diagnostics (possibly bounded), configuration errors, and a search-completeness indicator. Each proposal preserves its source method, target tuple, operation contract, tree witnesses, task context, assumptions, residuals, and validation-required status.

The budget is a search control, not a confidence score. A truncated search must not report that no other candidates exist. A deterministic ordering by canonical identifiers is sufficient initially; it is not a ranking of expected usefulness.

## 8. Algorithm A: deterministic pair evaluation

``` text
function evaluate(source, target, task, snapshot):
    require_valid_snapshot(snapshot)
    require_eligible_source(source, snapshot.cluster)
    require_well_formed_records(source, target)

    checks = [operation_contract_check(source, target, task),
              task_scope_check(target, task)]
    witnesses = []
    for slot in [S, A, B]:
        x = resolve(source[slot], snapshot.tree[slot])
        y = resolve(target[slot], snapshot.tree[slot])
        result = relation_check(x, y, snapshot.tree[slot])
        checks.append(result.status)
        witnesses.append(result.witness_or_diagnostic)

    if FAIL in checks:
        return REJECTED, witnesses, checks
    if UNRESOLVED in checks:
        return UNRESOLVED, witnesses, checks
    return FORMAL_TRANSFER_PROPOSAL, witnesses, checks
```

Configuration and schema errors are handled separately from semantic rejection. All checks are retained when feasible, even when one fails, because the location of failure is useful to subsequent research. No LLM call is required.

## 9. Algorithm B: bounded candidate generation

Define the neighborhood N_T(x) as the union of x, its immediate siblings, and its descendants. For each eligible source, intersect each neighborhood with the corresponding finite task binding domain. A task may provide joint binding constraints rather than independent domains.

``` text
function propose(task, snapshot, budgets):
    validate_configuration(task, snapshot, budgets)
    result = new_result()
    for source in stable_eligible_sources(task, snapshot):
        if work_budget_exhausted(): return truncated(result)
        charge_work_for_source_and_index_queries()
        domains = {}
        for slot in [S, A, B]:
            domains[slot] = bounded_neighborhood_query(
                source[slot], snapshot.tree[slot], task.domain[slot])
            if query_incomplete(): mark_truncated(result)
        for binding in lazy_stable_join(domains, task.joint_constraints):
            if work_budget_exhausted(): return truncated(result)
            charge_work_for_binding()
            target = bind(binding, source.operation)
            decision = evaluate(source, target, task, snapshot)
            if decision.is_admitted:
                merge_provenance_or_add(result, target, source, decision)
                if unique_candidate_budget_reached():
                    return truncated(result)
            else:
                retain_bounded_diagnostic(result, decision)
    return result
```

This pseudocode assumes complete source bindings and a finite task domain. Partial sources and unresolved task slots are reported through a separate retrieval/clarification path. Implementations must charge traversal, filtering, and join work, not only admitted candidates; otherwise an empty-result query could consume unbounded resources. A budget reached exactly at the end may conservatively be reported as truncated unless exhaustion is independently established.

A candidate key includes the normalized target semantic core, contract version, and context. Multiple source paths are preserved as separate provenance entries. Deduplication must not discard conflicting assumptions or evidence.

## 10. Retrieval versus synthesis

Intersecting indexes of existing method identifiers retrieves stored methods. It cannot by itself produce an unseen tuple. IBMT therefore distinguishes a record retrieval path from a binding synthesis path.

Suppose the library contains (S1,A1,O,B1) and (S2,A1,O,B1), and the StateB tree contains a related node B2. A task-compatible join may propose (S2,A1,O,B2) even if no record has that tuple. This is a new proposal relative to the snapshot, not necessarily a novel method in the wider literature.

The system must report whether a target already exists, is a new binding of known nodes, or requires an unsupported new node. The last category is outside the deterministic MVP. A held-out evaluation must prevent target methods or their validation outcomes from leaking into the source library.

## 11. Complexity and search control

Let k be the number of eligible sources, n_i the number of nodes in tree i, h_i its height, and d_i the size of the task-filtered neighborhood for a particular source. With parent pointers, a pair check costs O(h_S + h_A + h_B) in the worst case, excluding semantic resolution and task predicates. Same and immediate sibling checks are constant time with indexed identifiers. A static DFS interval index can make ancestry checks constant time after O(n_i) preprocessing; materializing a path witness still costs up to O(h_i).

Neighborhood enumeration may visit O(n_i) nodes per tree in the worst case. An unconstrained product has d_S d_A d_B bindings per source. Across k sources the sum of these products bounds the naive enumeration, not the number of distinct targets. Task filtering, lazy joins, and work budgets are therefore essential. No claim of polynomial improvement over other proposal generators follows merely from the use of trees.

For the MVP, use a small in-memory index, finite domains, stable iteration, and explicit truncation. More sophisticated MES-style calling and echoing can be evaluated later as an alternative retrieval mechanism without changing the predicate.

## 12. Worked example: biomimetic transfer

Consider a recorded jump by an adult cat from a floor to a chair. A candidate proposes another adult cat jumping from the same kind of floor to a low stool. Under a curated subject tree the cats may be siblings, the initial states Same, and the target platforms siblings under an appropriate platform category. If the operation contract remains unchanged, the structural rule admits the proposal.

An injured cat may pass the same classification relation while being unable to jump safely. A wet floor may invalidate traction assumptions. A platform may be unstable. These are counterexamples to treating hierarchy as practical feasibility, not necessarily to the structural predicate itself.

This example is conceptual and does not propose animal experimentation. Its engineering role is to expose the separation between method proposal, execution capability, and evidence.

## 13. Worked example: digital binary search

Use a source method whose operation is generic comparator-based binary search, contract v1. The executor accepts an ordered random-access sequence and a target under a consistent comparator. The output is any matching index, or a not-found sentinel if no match exists. Duplicate values do not require the first matching index.

| Slot      | Source                              | Target                                | Witness |
|-----------|-------------------------------------|---------------------------------------|---------|
| Subject   | Generic search executor             | Same executor                         | Same    |
| StateA    | Ordered integer sequence and target | Ordered timestamp sequence and target | Sibling |
| Operation | Generic binary search v1            | Same contract                         | Fixed   |
| StateB    | Matching index or not-found         | Same contract                         | Same    |

The StateA nodes share a declared immediate parent representing comparator-compatible ordered sequences. The target tuple is absent from the source library. The kernel emits a formal proposal. A domain plugin binds timestamp data and comparator to the existing executor, then tests the result against an independent linear scan.

The validator checks that a returned index is in bounds and matches the target under the comparator; a not-found result is valid only if the independent scan finds no match. Comparing exact indexes would be incorrect for duplicates under this contract.

Negative fixtures include unsorted inputs, incompatible comparators, NaN under an ordering that does not handle it, and a target output requiring the first occurrence. A correctly represented stronger output requirement may still be a descendant and pass structural admission; the operation contract cannot guarantee it. The validator or a separate contract compatibility check must expose that residual. Invalid inputs should be detected as precondition failures rather than silently treated as valid search trials.

See [EX-002](../examples/EX-002-Binary-Search-Method-Transfer-Lab.md) for the planned experiment. No execution results are reported in this paper.

## 14. Cross-dimensional compatibility

Independent slot relations do not establish joint compatibility. An executor may support one comparator interface, an input may require another, and the desired output may demand a guarantee not supplied by the operation. Each field may appear plausible in isolation.

Define a domain-specific feasibility predicate F(M,context). In general,

$$H(M_1,M_2)\not\Rightarrow F(M_2,context).$$

The MVP preserves this gap explicitly. Known task violations may reject a candidate before execution, but absent compatibility evidence is not silently assumed true. A Cross-Dimensional Compatibility Residual records implicated slots, expected contract, observed evidence, and alternative explanations. The system should not automatically blame the nearest tree edge.

A future compatibility operator may capture recurring cross-slot constraints. Its usefulness must be established by evidence rather than by adding a new permanent perspective for every failure.

## 15. From proposal to method-learning closure

The kernel belongs primarily to the proposal-generation Brain Unit of DGML-IFL. Execution, validation, and falsification remain separate responsibilities.

``` text
RAW_CANDIDATE
    -> FORMAL_TRANSFER_PROPOSAL
    -> TESTED_PROPOSAL
        -> VALIDATED_METHOD (within recorded scope)
        -> FALSIFIED_PROPOSAL (within recorded scope)
        -> INCONCLUSIVE (more evidence required)
```

Rejected and unresolved candidates remain distinct from tested failures. A successful test suite supplies bounded evidence, not universal proof. Execution errors, infrastructure failures, and invalid test fixtures must be distinguished from method failures.

A validated target can be added as a new native method record with a transfer edge linking its source, changed slots, relation witnesses, and evidence. Failed attempts remain in the evidence ledger. A later task can use the validated record as a source. Historical decisions retain their original tree versions. This feedback step is necessary to demonstrate learning rather than repeated recommendation.

See [SPEC-005](../specs/SPEC-005-Execution-Validation-and-Evidence-Contract.md) and [SPEC-006](../specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md).

## 16. Minimal conformance suite

| ID  | Fixture                                                   | Expected behavior                               |
|-----|-----------------------------------------------------------|-------------------------------------------------|
| C01 | All slots Same; fixed operation                           | Admit                                           |
| C02 | Immediate sibling substitution                            | Admit with parent witness                       |
| C03 | Deep descendant substitution                              | Admit with path witness                         |
| C04 | Reverse descendant (ancestor target)                      | Reject                                          |
| C05 | Cousins with distant common ancestor                      | Reject                                          |
| C06 | Same operation label, different contract version          | Reject                                          |
| C07 | Unknown required state                                    | Unresolved                                      |
| C08 | Explicit unconstrained query slot, concrete valid binding | Evaluate normally                               |
| C09 | Unconstrained slot without concrete binding               | Unresolved                                      |
| C10 | Cycle or multiple designated parents                      | Configuration error                             |
| C11 | All relations pass, joint feasibility fails               | Structural admission may pass; validation fails |
| C12 | Two sources generate same target                          | One target, both provenance paths               |
| C13 | Candidate or work budget exhausted                        | Explicit truncation                             |
| C14 | Tree revised after proposal                               | Historical witnesses unchanged                  |
| C15 | Unseen tuple of known nodes                               | Synthesis possible                              |
| C16 | Cross-cluster target outside permitted scope              | Reject or exclude by scope                      |

These are proposed test requirements, not executed conformance results. SPEC-003 will define the normative interface and fixtures.

## 17. Minimal experimental design

Begin with a small curated library and a single generic search operation. Freeze source records, tree snapshots, target tasks, and validation criteria before evaluation. Include held-out valid transfers, structurally plausible invalid transfers, and valid transfers outside the selected tree neighborhood. The last category is necessary to expose false negatives.

Compare exact-match imitation, hierarchical transfer, and bounded unrestricted substitution over the same known field domains. Use comparable candidate and validation budgets and report actual work consumed. A later experiment may add independent LLM generation and dual-plane fusion under the same operation contract.

Report admitted candidates, distinct validated targets, invalid and inconclusive outcomes, unresolved queries, search truncation, generation work, validation cost, and provenance completeness. Where an independently enumerated finite reference set exists, measure valid-target coverage against it. Otherwise report discovered validated targets without claiming global recall. Distinguish previously stored targets from held-out targets.

To demonstrate a learning delta, archive validated transfers and evaluate a second task batch with and without the new records under identical conditions. A successful second-batch improvement would support a bounded reuse claim; it would not yet establish automatic learning of transfer operators.

## 18. Falsifiable claims and failure criteria

The structural predicate is a definition; its implementation can be tested for conformance. Its usefulness is empirical. The following are proposed research tests aligned with the program registry, not new claims of demonstrated performance:

- H-001: canonical imitation is a special case of the defined transfer rule; test the relation and contract semantics for consistency.
- H-002: the kernel can generate useful held-out method bindings; failure to generate any validated unseen target in a suitable fixture weakens the practical claim.
- H-003: method-relevant trees improve screening relative to general taxonomies; compare frozen trees on held-out tasks and count both false admissions and missed valid targets.
- H-008: a digital execution and validation environment can close the learning loop; require evidence-backed archival and subsequent reuse, not merely candidate generation.

If hierarchical transfer provides no useful coverage gain over exact matching, or its validation cost exceeds that of bounded unrestricted substitution without compensating benefits, report the negative result. Tree construction and maintenance effort must also be accounted for when assessing longer-term economics.

## 19. Hybrid extension without loss of baseline independence

The deterministic kernel is intentionally incomplete. A general taxonomy may miss method-relevant relations, and persistent trees cannot economically encode every practical factor. An LLM can critique SI proposals or independently generate candidates under the same fixed-operation contract.

The independent LLM channel must not be restricted to the SI neighborhood. Its candidates retain separate admission provenance and must not be mislabeled as passing H. Fusion compares normalized targets, agreement, differences, and residuals; neither agreement nor an LLM rationale is proof. See [IBMT-006](IBMT-006-Heterogeneous-SI-LLM-Dual-Plane-Method-Transfer.md).

Repeated validated differences may motivate new perspectives, CCC/MDT structures, or reusable transfer operators. These are hypotheses for [IBMT-007](IBMT-007-Growing-Transfer-Intelligence-CCC-and-MDT.md), not requirements for the first kernel. Scoring and decision-depth research are deferred to [EXT-004](../extensions/EXT-004-Method-Transfer-Scoring-and-Decision-Depth.md).

## 20. Limitations and research lineage

The first kernel is limited to curated trees, known nodes, bounded clusters, fixed operation, complete bindings, and explicit task domains. It cannot establish semantic containment merely by checking tree topology. It may reject useful analogies, admit infeasible combinations, or reproduce errors in its source knowledge. It does not learn new operations or automatically construct a world model.

UTN motivates identity and localization; CEVI motivates contextual equivalence and validation boundaries; MET motivates method transfer; MES-SI and Multi-Plane motivate organizational access paths; DGML-IFL supplies the larger learning closure. These are internal research connections, not independent empirical evidence.

The proposed mechanism is related to analogical reasoning, case-based reasoning, ontology-guided retrieval, planning, and program synthesis. A systematic literature comparison is still required before making novelty or performance claims. See [BASELINES-AND-RELATED-WORK](../research/BASELINES-AND-RELATED-WORK.md).

## 21. Conclusion

IBMT begins with a deliberately small computational mechanism: preserve an operation, relax three contextual equivalence constraints along explicit hierarchical relations, and generate a bounded set of auditable proposals. Its structural decisions are reproducible and localizable; their practical value remains subject to independent validation.

The important research opportunity is not that a tree can replace all method intelligence. It is that a small transfer kernel may provide a repeatable starting point for discovering new methods, accumulating evidence, and eventually learning better transfer operators. Digital computation provides a particularly accessible environment in which to test this proposition without waiting for general intelligence or comprehensive physical-world understanding.

The next step is conformance before runtime, followed by a small executable experiment and explicit falsification. The long-term ambition must not obscure the modest and independently testable starting point.

## Repository navigation

- Previous: [IBMT-004 — Method Clusters and Hierarchical Differential Trees](IBMT-004-Method-Clusters-and-Hierarchical-Differential-Trees.md)
- Next: [IBMT-006 — Heterogeneous SI–LLM Dual-Plane Method Transfer](IBMT-006-Heterogeneous-SI-LLM-Dual-Plane-Method-Transfer.md)
- Normative contract (planned): [SPEC-003 — Hierarchical Transfer Kernel](../specs/SPEC-003-Hierarchical-Transfer-Kernel.md)
- Validation: [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- Strategic context: [IBMT-009 — Digital-First Method Learning Hypothesis](IBMT-009-Digital-First-Method-Learning-Hypothesis.md)

------------------------------------------------------------------------

*IBMT Research Project No. 100 · Specification-first · Digital-first · Open to falsification and Collective Learning.*
