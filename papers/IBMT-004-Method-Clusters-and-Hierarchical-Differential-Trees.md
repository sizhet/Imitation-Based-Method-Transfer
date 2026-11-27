# IBMT-004 --- Method Clusters and Hierarchical Differential Trees

**From Accumulated Transfer Experience to Method-Relevant Organizational Structures**

  -------------------------------------------------------------------------------------------------------
  Metadata                            Value
  ----------------------------------- -------------------------------------------------------------------
  Research program                    Imitation-Based Method Transfer (IBMT)

  Research project                    No. 100

  Authors                             Sizhe Tan & GPT-Obot

  Version                             v0.1.0

  Research date                       2026-11-26

  Status                              Proposed structural design; implementation and validation pending

  License                             Apache-2.0
  -------------------------------------------------------------------------------------------------------

## Abstract

A method library becomes a source of method-generation intelligence when its accumulated experiences can be organized into reusable relations rather than merely retrieved as isolated records. IBMT proposes Method Clusters and four field-specific hierarchical differential trees over Subject, StateA, Operation, and StateB. Clusters preserve shared method ancestry; trees expose contextual sameness, sibling relations, and directional containment for candidate generation. The native Subject-SOS record remains authoritative, while organizational projections provide alternative access paths. This paper defines the proposed organization, its relationship to the fixed-operation transfer kernel, the distinction between taxonomic and method-relevant hierarchy, and the treatment of missing information, cross-dimensional incompatibility, and structural evolution. It also introduces a bounded perspective policy: persistent trees provide inexpensive reusable computation, while LLMs may supply task-specific perspectives and independent proposals without forcing permanent structural proliferation. The design is a computational hypothesis, not an assertion that biological intelligence uses these structures or that hierarchical proximity guarantees successful transfer.

**Keywords:** method clusters, hierarchical differential trees, Subject-SOS, contextual equivalence, containment, method transfer, organizational planes, residual localization, SI--LLM hybrid intelligence.

## 1. Motivation and research scope

A collection of successful methods is not yet a method-learning mechanism. A library may contain many working algorithms and still be unable to identify which parts of one method can be transferred to a new problem. IBMT asks whether the accumulated history of imitation and transfer can itself become a computational resource for subsequent transfer.

The starting point is deliberately modest: preserve the operation, identify related subjects and states, and admit structurally plausible proposals for validation. A small library, manually constructed trees, and a deterministic query engine are sufficient to investigate this proposition. Automatic ontology construction, general analogy, operation synthesis, and unrestricted method composition are not prerequisites.

This paper connects [IBMT-003](IBMT-003-Subject-SOS-Method-Representation.md), which defines the native representation, to [IBMT-005](IBMT-005-Hierarchical-Method-Transfer-MVP-Algorithm.md), which defines the candidate-generation kernel. The machine-readable contract is reserved for [SPEC-002](../specs/SPEC-002-Method-Cluster-and-Differential-Tree-Schema.md).

## 2. From transfer experience to Method Clusters

Let a native method be represented by

$$M_i=(S_i,A_i,O_i,B_i).$$

A validated transfer experience connects a source method to a target method and records the changes, context, and validation evidence. For example, a binary-search procedure for ordered integers may be transferred to ordered timestamps while retaining the operation contract. The successful transfer becomes a new record, not a destructive edit of the source.

A Method Cluster is a bounded organizational collection of method records associated with a declared common method ancestor or template. The ancestor may be a historical source or an explicitly constructed abstraction. These two kinds of ancestry must not be confused: a shared abstract template does not establish historical derivation.

A proposed cluster contains a stable identifier, anchor reference, anchor kind, operation contract, perspective context, member references, transfer-edge references, and version. Membership is an organizational claim, not proof that every member can transfer to every other member. Records may belong to multiple clusters under different contexts. For the first MVP, cluster membership is manually curated and cross-cluster expansion is disabled by default.

A transfer edge should preserve source and target identifiers, changed slots, unchanged operation, relation witnesses, validation scope, evidence references, and outcome. Failed proposals remain in the evidence ledger but do not become validated cluster members merely by being proposed.

## 3. Two distinct meanings of ancestry

IBMT separates method lineage from field hierarchy.

  -------------------------------------------------------------------------------------------------------
  Structure                 Nodes                         Edge meaning
  ------------------------- ----------------------------- -----------------------------------------------
  Method lineage            Method records or templates   Documented derivation or declared abstraction

  Field differential tree   Field concepts or values      Contextual specialization or containment
  -------------------------------------------------------------------------------------------------------

Two methods derived from the same source may be lineage siblings without having sibling subjects or states. Conversely, two field values may be siblings even when no transfer between their methods has been attempted. Conflating these relations would turn a retrieval convenience into unsupported evidence.

The lineage may eventually be a directed acyclic graph with multiple sources. The first MVP may restrict each transfer to one source and maintain a simple rooted lineage. Field trees are separately versioned and need not mirror the lineage topology.

## 4. Native records and organizational planes

The native plane stores the Subject-SOS records, operation contracts, provenance, and evidence. The organizational plane stores references and relation assertions used to locate relevant records. Reorganizing a tree must not silently change the semantics or evidence of a native method.

![Method clusters and four differential trees](../figures/Fig-004-Method-Clusters-and-Four-Differential-Trees.png)

*Figure 4. Planned illustration of native method records, cluster membership, and four independent organizational projections.*

For a cluster C and a declared perspective P, define four projections:

$$T_S^{C,P},\quad T_A^{C,P},\quad T_O^{C,P},\quad T_B^{C,P}.$$

Each projection indexes the corresponding slot of a method record. A node may reference many records; a record may have multiple explicitly justified projections in different contexts. The tree is not a duplicate method database. Its purpose is localization and candidate discovery.

The four projections are logical dimensions, not a requirement to build four physically separate services. An ordinary in-memory adjacency index or relational table is adequate for the MVP. The Operation tree may be represented by a single root and operation node when the cluster uses one fixed contract.

## 5. What makes a tree differential?

A hierarchical differential tree is a rooted organization in which a child refines a parent under a declared perspective. An edge records the distinguishing constraint or property change rather than merely a label.

For example, a parent concept may represent ordered sequences with a compatible comparator. Children may refine the element domain to integers, timestamps, or strings. The shared ordering requirement remains explicit; the child-specific domain is the differential information.

An edge should state the parent, child, perspective, refinement description, supporting evidence or definition, and applicable scope. A child may inherit constraints only when the declared refinement semantics justify inheritance. Arbitrary differences, similarity scores, and observed co-occurrence are not sufficient to establish containment.

A structural tree can be checked for unique identifiers, one designated parent per non-root node, acyclicity, and valid references. Semantic containment requires additional domain evidence. Passing structural conformance does not prove that the tree is semantically correct.

## 6. Hierarchical equivalence and directional containing

For a tree T with perspective P and version v, define

$$R_{T,P,v}(x,y)=Same(x,y)\lor Sibling(x,y)\lor Descendant(x,y).$$

The source is x and the proposed target is y.

  ----------------------------------------------------------------------------------------------------------
  Relation                MVP meaning                                                Direction
  ----------------------- ---------------------------------------------------------- -----------------------
  Same                    Same canonical node under the declared context             Symmetric

  Sibling                 Distinct nodes with the same designated immediate parent   Symmetric

  Descendant              A nonempty downward path from source to target             Directional
  ----------------------------------------------------------------------------------------------------------

A target ancestor is not admitted by the descendant rule. Cousins and arbitrary nodes sharing a distant root are not admitted by the sibling rule. Such relations may be investigated later as explicit extensions.

Sibling is a structural relation, not mathematical equality or a guarantee of behavioral equivalence. Descendant denotes contextual refinement, not a proof that every operation valid at the source is valid at the target. The expression Hierarchical Equivalence/Containing is used here as an operational family of proposal relations, not as a single equivalence relation. In particular, the union above is neither generally symmetric nor transitive.

A relation witness should include the source and target nodes, relation type, parent or path, perspective identifier, tree version, and supporting assertions. This makes the decision reproducible and localizable.

## 7. Method-relevant hierarchy versus general taxonomy

A general taxonomy answers what an entity is. A method-relevant hierarchy answers which distinctions matter for a particular operation and transfer objective. The two may coincide, but need not.

Consider a cat jumping from a floor to a chair. An injured adult cat may be taxonomically very close to the source cat yet lack the required capability. A mechanically capable robot may be taxonomically remote but satisfy a related movement contract. Neither observation proves that the same concrete jumping operation is transferable.

The computational counterpart is binary search. Integers and timestamps are different nominal types, but may share the ordering and comparison properties required by a generic search procedure. Conversely, two arrays of floating-point values may differ critically if one contains NaN under a comparator that does not establish the required ordering.

The relevant perspective is therefore conditional on the operation, its abstraction level, and the target requirements. A tree should declare this context rather than present its hierarchy as universally meaningful. CEVI motivates the distinction between contextual equivalence and unconditional equality; UTN motivates explicit identity, typing, granularity, and localization.

## 8. Four field projections in practice

  ---------------------------------------------------------------------------------------------------------------------------
  Projection              Example organizing property                       Important residual
  ----------------------- ------------------------------------------------- -------------------------------------------------
  Subject                 Executing capability or supported interface       Actual capability may differ from declared type

  StateA                  Input structure and preconditions                 A required condition may be absent

  Operation               Algorithm identity, contract, abstraction level   Same name may conceal different semantics

  StateB                  Output contract or goal refinement                Target may demand stronger guarantees
  ---------------------------------------------------------------------------------------------------------------------------

The StateA and StateB trees are role-specific even when they refer to the same underlying world entity. An ordered sequence as input and an ordered sequence as output may impose different contracts. Likewise, a subject's classification should not be used as a substitute for its capability evidence.

The Operation tree is retained as a future organizational resource, but the first transfer kernel does not traverse it to substitute operations. Fixed operation means a compatible canonical identity and declared contract/version, not merely identical spelling. Any change to that contract belongs to a separately governed extension.

## 9. Fixed-operation candidate generation

Given a source method M1 and a candidate M2, the basic rule for complete, constrained records is

$$O_2=O_1\quad\land\quad R_S(S_1,S_2)\quad\land\quad R_A(A_1,A_2)\quad\land\quad R_B(B_1,B_2).$$

Operation equality is interpreted under the fixed-operation contract. Each relation is evaluated against the declared tree snapshot. A candidate satisfying this rule is eligible for formal proposal admission, subject to schema and scope checks. It is not thereby validated.

An efficient implementation can query each tree independently, intersect candidate identifiers or compatible slot bindings, and construct a bounded set of new Subject-SOS proposals. The system must distinguish retrieval of existing records from synthesis of new tuples. Intersecting record identifiers alone cannot generate an unseen combination of fields.

``` text
source = load_native_method(source_id)
cluster = load_cluster_snapshot(cluster_id, version)
assert operation_contract_matches(source, task)
S = related_nodes(cluster.subject_tree, source.S)
A = related_nodes(cluster.initial_state_tree, source.A)
B = related_nodes(cluster.result_state_tree, source.B)
for binding in bounded_task_compatible_join(S, A, B, task):
    proposal = bind(source.operation, binding)
    if schema_valid(proposal) and relation_witnesses_complete(proposal):
        emit_formal_proposal(proposal, witnesses, validation_required=True)
```

The join is bounded by the target task, available bindings, and a declared candidate budget. This avoids an unrestricted Cartesian product. The pseudocode is illustrative; the authoritative kernel contract will be specified in SPEC-003.

## 10. Partial knowledge and unresolved relations

As established in IBMT-003, Operation is mandatory and at least one of the remaining slots must be semantically constrained for a minimal record. A record such as "a cat can jump" may be useful capability knowledge without specifying the starting or ending state.

Missingness must not be treated as an automatic match. Unknown indicates missing knowledge; Unspecified indicates an omitted field; Unconstrained indicates an explicitly declared absence of a constraint within a scope. These meanings must remain distinct.

For the first complete-transfer kernel, unresolved required slots produce an unresolved candidate or a request for additional information rather than a formal proposal. Partial records can be indexed on known fields and retrieved as evidence or source hints. Explicitly unconstrained fields may be bound by the task, but any required relation must still be established before admission. This conservative policy is a proposed MVP choice, to be finalized in SPEC-001 and SPEC-003.

## 11. Worked example: a digital method cluster

Suppose a validated source method uses a generic binary-search contract to locate a target in an ordered integer sequence. The output is a matching index or a not-found sentinel. The implementation accepts a comparator, and its contract requires a consistent ordering and an input sorted under that comparator.

  -----------------------------------------------------------------------------------------------------
  Slot                    Source                                Candidate
  ----------------------- ------------------------------------- ---------------------------------------
  Subject                 Generic search executor               Same executor

  StateA                  Ordered integer sequence and target   Ordered timestamp sequence and target

  Operation               Generic binary search, contract v1    Same contract

  StateB                  Matching index or not-found           Same output contract
  -----------------------------------------------------------------------------------------------------

Under an explicitly constructed method-relevant StateA tree, the two input types may be siblings beneath ordered comparator-compatible sequences. The other two relations are Same. The kernel admits the candidate for execution and testing.

Now consider an unsorted timestamp sequence. It may share the nominal timestamp type, but it does not satisfy the source operation's ordering precondition. If the tree omits ordering, the proposal may pass structural admission and fail validation. The resulting residual identifies a missing method-relevant constraint. If the tree already represents ordering correctly, the candidate should be excluded or flagged before execution.

The example assumes a generic comparator-based operation from the outset. Replacing a hard-coded integer implementation with a new generic algorithm would require a separate implementation adaptation or operation-contract analysis. No experiment is reported here.

## 12. Cross-dimensional compatibility residuals

Independent field relations cannot establish joint feasibility. A subject may be capable of processing timestamps, an input may be ordered, and an output may be a valid index, yet the particular executor may lack the comparator required for that input. The relevant failure lies in the interaction between fields rather than in any single hierarchy.

IBMT calls this a Cross-Dimensional Compatibility Residual. The MVP should record the implicated slots, observed failure, expected contract, evidence, and unresolved causal alternatives. It should not automatically attribute the failure to the nearest tree edge.

Potential future structures include explicit compatibility predicates, CCC relations, and MDT structures that organize recurring cross-field differences. These are proposed evolution targets, not mandatory components of the initial kernel.

## 13. Perspective explosion and the SI--LLM boundary

Building a persistent tree for every practical factor is neither necessary nor economically attractive. Capability, environment, timing, resource limits, and their combinations can produce a large number of contextual views. Many are useful only once.

IBMT proposes three perspective lifecycles:

-   Persistent: curated, stable, reusable structures used by the deterministic kernel.
-   On-demand: task-specific perspectives supplied by a human, LLM, or other service.
-   Emerging: recurring, evidence-supported perspectives being evaluated for persistence.

An LLM can critique a tree-admitted proposal, identify missing factors, or independently propose a transfer outside the tree's reach. Its output is a rationale or candidate, not a certified relation witness. The independent channel must not be forced to accept the SI tree's candidate set; otherwise its discovery advantage may be lost. Both channels retain the same task and fixed-operation contract for controlled comparison.

The fusion layer records overlap, SI-only candidates, LLM-only candidates, and conflicts after semantic normalization. Agreement is not proof; disagreement is not necessarily an error. Validated differences can become evidence for future tree refinement. See [IBMT-006](IBMT-006-Heterogeneous-SI-LLM-Dual-Plane-Method-Transfer.md) and [EXT-002](../extensions/EXT-002-Perspective-Lifecycle-and-On-Demand-LLM.md).

## 14. From native search to multiple organizational planes

The four projections are a small example of multi-plane organization. Native records preserve method semantics; organizational planes expose alternative access paths. A query can independently call each relevant plane, collect relation witnesses, and combine responses at the candidate-generation boundary.

This resembles the Calling--Echoing--Grouping pattern proposed in MES-SI. However, IBMT does not require distributed agents or a full Mountain-Echo Search implementation. Ordinary indexed lookups can provide the same logical separation for the first experiment. The native algorithm and organizational retrieval algorithm remain distinct; their outputs meet at the proposal join.

A future system may learn which plane to query, at what granularity, and under which budget. Such a routing strategy is itself a possible method-learning problem. See [EXT-003](../extensions/EXT-003-Multi-Plane-Organizational-Method-Transfer.md).

## 15. Structural evolution and growing transfer intelligence

A successful transfer should not automatically create a new hierarchy. A single observation may be accidental, narrow, or dependent on an unrecorded condition. A failed transfer should not automatically delete a relation either.

A proposed evolution loop is:

1.  Archive the candidate, relation witnesses, execution conditions, and outcome.
2.  Localize the residual to a field, cross-field interaction, operation contract, or unresolved source.
3.  Collect recurring evidence and counterexamples under comparable contexts.
4.  Propose a structural delta: refine a node, add a constraint, revise a projection, or introduce a perspective.
5.  Validate the delta against held-out tasks and preserve the previous version for replay or rollback.
6.  Promote the delta only when its declared benefit and maintenance cost justify persistence.

This connects to CDE-style constrained evolution and DGML-IFL's falsification/localization loop. Over time, recurring successful transfer patterns may become reusable transfer operators or motivate CCC and MDT structures. Whether these structures improve later method learning is a separate empirical question addressed in [IBMT-007](IBMT-007-Growing-Transfer-Intelligence-CCC-and-MDT.md).

## 16. Minimal implementation and complexity boundaries

A first implementation can use a small JSON method library, explicit cluster membership, four parent maps, child adjacency lists, and inverted indexes from nodes to method identifiers. All tree and operation versions should be pinned for a run.

With parent maps, Same and designated-parent Sibling checks require constant-time dictionary lookups under ordinary hashing assumptions. Descendant checks can walk parent pointers in time proportional to tree height. A static tree can alternatively use entry/exit intervals after linear preprocessing to answer ancestry queries in constant time; updates require rebuilding or maintaining the index. Enumerating related nodes and joining slot candidates remains output-sensitive and may dominate cost.

No general sublinear search or scalability claim follows from these observations. Candidate budgets, duplicate suppression, task constraints, and explicit truncation reports are necessary. A truncated search is not evidence that no valid transfer exists.

## 17. Conformance and proposed experiments

  ----------------------------------------------------------------------------------------------
  Test                                     Expected behavior
  ---------------------------------------- -----------------------------------------------------
  Same canonical node                      Return Same witness

  Distinct immediate siblings              Return Sibling witness with parent

  Source ancestor of target                Return Descendant witness with path

  Target ancestor of source                Reject under the basic directional rule

  Cousins with common distant root         Reject under immediate-sibling rule

  Different perspective or stale version   Do not silently compare; resolve or report mismatch

  Cycle or dangling node reference         Fail structural conformance

  Unknown required field                   Return unresolved, not automatic admission

  Different operation contract             Reject fixed-operation admission

  All relations pass but execution fails   Preserve formal proposal and falsification evidence

  Search budget exhausted                  Report truncation and unexplored scope
  ----------------------------------------------------------------------------------------------

The first empirical study should compare exact matching, generic taxonomy trees, method-relevant trees, and bounded unconstrained substitution on the same held-out task family. A later study adds LLM-only and hybrid channels. Freeze the initial library and tree snapshots before evaluation to avoid leakage from target solutions. Record candidate coverage, validated yield, invalid proposal rate, unique validated discoveries, construction and maintenance cost, query cost, and validation cost. Where the valid target universe is unknown, report coverage against a declared reference set rather than claiming exhaustive recall.

The principal hypotheses are that method-relevant trees can improve proposal selectivity over generic taxonomies and that accumulated validation evidence can support useful structural refinement. Both may fail if curation costs outweigh retrieval benefits or if relevant constraints are too context-dependent. No performance measurements are claimed in this paper.

## 18. Open questions and research boundaries

How should a common ancestor be selected when several abstractions are plausible? When is a refinement better represented as a tree edge, a cross-field predicate, or a separate plane? How should contradictory contextual assertions be reconciled without erasing their provenance? How much human curation is required before a tree becomes useful? Can transfer operators be learned from a small number of validated experiences without overgeneralization?

These questions motivate future Relay rather than expansion of the first kernel. Hierarchical indexing, ontology-based reasoning, case-based reasoning, and analogical retrieval are established neighboring research areas. IBMT's proposed contribution is their particular organization around Subject-SOS, fixed-operation candidate generation, explicit residuals, and a growing method-learning closure. A systematic related-work assessment is still required before making novelty or comparative-performance claims.

## 19. Conclusion

Method Clusters preserve the ancestry and evidence of accumulated method knowledge. Hierarchical differential trees expose reusable, contextual relations for low-cost proposal generation. Their separation from native records allows organizational structures to evolve without silently rewriting method semantics.

The key principle is not to organize every conceivable perspective in advance. It is to organize enough validated, method-relevant knowledge to make the next transfer easier, while preserving the ability to discover what the existing organization misses.

The first IBMT kernel can therefore remain small: four logical projections, a fixed operation, three directional relation checks, a bounded candidate join, and explicit validation obligations. Its larger research opportunity lies in determining whether the experience accumulated through this simple mechanism can progressively improve the mechanism itself.

## Companion documents

-   [IBMT-001 --- Grand Architecture and Research Thesis](IBMT-001-Grand-Architecture-and-Research-Thesis.md)
-   [IBMT-003 --- Subject-SOS Method Representation](IBMT-003-Subject-SOS-Method-Representation.md)
-   [IBMT-005 --- Hierarchical Method Transfer MVP Algorithm](IBMT-005-Hierarchical-Method-Transfer-MVP-Algorithm.md)
-   [SPEC-002 --- Method Cluster and Differential Tree Schema](../specs/SPEC-002-Method-Cluster-and-Differential-Tree-Schema.md)
-   [EX-002 --- Binary Search Method Transfer Lab](../examples/EX-002-Binary-Search-Method-Transfer-Lab.md)
-   [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

*Companion links follow the planned v0.1.0 repository structure; some targets and figures are pending creation.*
