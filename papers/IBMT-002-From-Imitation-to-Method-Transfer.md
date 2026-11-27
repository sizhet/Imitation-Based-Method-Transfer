# IBMT-002 --- From Imitation to Method Transfer

**Subtitle:** Bio-Inspired Method Learning through Controlled Relaxation of Equivalence Constraints\
**Authors:** Sizhe Tan & GPT-Obot\
**Research Project:** IBMT --- Research Project No. 100\
**Version:** v0.1.0\
**Research initiation:** 2026-11-26\
**Status:** Conceptual framework and proposed algorithmic hypotheses; not an empirical report\
**License:** Apache-2.0

## Abstract

Imitation offers a low-complexity entry point into explicit method learning. Rather than requiring a learner to invent an operation from scratch, imitation begins with an observed or stored method and attempts to reproduce its relevant state transition. This paper proposes that a computational family of method-transfer mechanisms can be constructed by progressively relaxing the equivalence constraints that govern such reproduction. Using Subject-SOS (Subject, StateA, Operation, StateB), we distinguish strict structural reproduction, fixed-operation hierarchical transfer, and advanced hybrid transfer. Existing transfer experiences are organized into method clusters and differential trees, providing a bounded proposal-generation mechanism. An optional LLM plane supplies contextual judgments and independent proposals without requiring exhaustive persistent perspective structures. Candidate generation is explicitly separated from execution, validation, and learning. Animal behavior serves as an inspiration source, not as evidence that biological nervous systems implement the proposed algorithm. The initial engineering target is a controllable digital environment in which transfer proposals can be executed, falsified, and archived. The longer-term hypothesis is that validated transfer experiences may support the growth of reusable method-transfer operators.

**Keywords:** imitation, method transfer, digital biomimetics, Subject-SOS, hierarchical equivalence, constraint relaxation, structural intelligence, method learning

## 1. Research motivation

A system that can learn parameters within an existing method is not necessarily a system that can discover, select, or transfer methods. Conversely, a system need not invent entirely new methods before it can begin explicit method learning. A modest starting point is to reproduce an existing method under a closely related set of conditions.

IBMT investigates this starting point. Its central question is whether a controlled sequence of representational and computational relaxations can turn imitation into a useful proposal-generation mechanism for method learning.

The intended contribution is not a universal theory of imitation, nor a replacement for established imitation learning, analogical reasoning, or transfer learning. It is a specification-oriented research program for explicit, traceable method transfer with a low implementation threshold.

## 2. Digital biomimetics as a discovery strategy

Animals display diverse forms of behavioral adaptation, including individual trial and error, social learning, and, in some species and contexts, imitation. These phenomena suggest useful questions for computational research: what is preserved when a behavior is reproduced, what changes when it is applied in a new situation, and what evidence establishes that the adaptation works?

Consider a cat observed jumping from a floor onto a chair. A second cat may perform a similar transition, or the same cat may jump onto a different platform. These observations motivate a representation that separates the acting subject, initial state, operation, and resulting state.

The example does not establish that the second cat learned by imitation. Similar behavior could arise independently through innate capabilities, exploration, or other learning mechanisms. Nor does it establish that cats use explicit symbolic hierarchies. IBMT borrows the structural question, not a claimed neural implementation.

Digital biomimetics therefore follows three steps:

1.  Identify a potentially useful behavioral regularity.
2.  Abstract a computational structure that can be specified and tested independently.
3.  Transfer that structure into an engineering domain with suitable execution and validation interfaces.

The inspiration domain and the implementation domain need not coincide.

## 3. Subject-SOS as a method representation

Let a method record be represented by

$$M=(S,A,O,B), \qquad S:A\xrightarrow{O}B.$$

Here, S denotes the subject, A the initial state or precondition, O the operation, and B the resulting state or postcondition. An operation is mandatory. Partial knowledge may constrain only one or more of the remaining fields; for example, `Cat: Jump` expresses a capability claim rather than a fully specified transition.

A complete transition record is not necessarily an executable method. It may require an implementation reference, environmental assumptions, parameter bindings, and an evidence record. These are associated metadata rather than replacements for the four core fields.

Unknown, unspecified, and explicitly unconstrained fields must remain distinguishable. In particular, unknown values cannot silently satisfy equivalence predicates. The initial transfer kernel operates on sufficiently specified records; partial records may support retrieval but require completion or explicit handling before admission.

See [IBMT-003](IBMT-003-Subject-SOS-Method-Representation.md) and [SPEC-001](../specs/SPEC-001-Subject-SOS-Method-Schema.md).

## 4. Imitation as a computational limiting case

For IBMT, strict structural imitation is defined relative to a declared representation and perspective. Let M1 be a source record and M2 a candidate reproduction. Define E_i as the declared equivalence relation for field i. The strict reproduction predicate is

$$I(M_1,M_2)=E_S(S_1,S_2)\land E_A(A_1,A_2)\land E_O(O_1,O_2)\land E_B(B_1,B_2).$$

This is an operational definition for the model, not a general definition of biological imitation. Two distinct subjects can be equivalent at a selected abstraction level without being identical individuals. Likewise, reproducing an observed outcome does not establish that the same causal process was used.

Strict imitation provides a useful baseline: the learner attempts to preserve all method-relevant constraints at the chosen granularity. Its search space is narrow, its structural rationale is relatively transparent, and its failures can expose missing conditions.

Even strict reproduction requires validation. Equivalence in the representation may omit physical, computational, or contextual conditions that determine success.

## 5. From imitation to controlled constraint relaxation

The basic transition from imitation to method transfer occurs when one or more field-equivalence requirements are replaced with explicitly permitted hierarchical relations.

For a declared differential tree T, define the directional relation

$$R_T(x,y)=[x=y]\lor\operatorname{Sibling}_T(x,y)\lor\operatorname{Descendant}_T(y,x).$$

The source is x and the target is y. Sibling means sharing an immediate parent; descendant means a proper descendant. The root, depth, and interpretation of each tree must be declared. Same-node identity is evaluated at the selected representation granularity.

The fixed-operation MVP admits a candidate when

$$P(M_1,M_2)=[O_1=O_2]\land R_{T_S}(S_1,S_2)\land R_{T_A}(A_1,A_2)\land R_{T_B}(B_1,B_2).$$

The operation equality is a canonical operation identity at a declared granularity, not merely equality of textual labels. Where strict equivalence classes are represented by canonical nodes, strict reproduction is included as the same-node special case of this predicate.

Relaxation is controlled: arbitrary substitutions, upward generalization, cross-cluster jumps, and operation replacement are not automatically admitted. The rule is a proposal-admission rule, not a theorem of method applicability.

The relation R is generally neither symmetric nor transitive. Repeated admitted transfers cannot be assumed to preserve applicability or justify unbounded chaining. Each transfer retains its own provenance and evidence requirements.

## 6. Three research levels

  --------------------------------------------------------------------------------------------------------------------------------------------------------
  Level             Mechanism                      Preserved constraint                                                                  Status
  ----------------- ------------------------------ ------------------------------------------------------------------------------------- -----------------
  L1                Strict structural imitation    All declared field equivalences                                                       Baseline

  L2                Hierarchical method transfer   Fixed operation; bounded relations on S, A, B                                         Core MVP

  L3                Advanced hybrid transfer       Explicitly governed operation changes, composition, or broader contextual relations   Extension
  --------------------------------------------------------------------------------------------------------------------------------------------------------

These levels describe an engineering progression, not an asserted evolutionary sequence in animals or a universal ordering of intelligence. The LLM-assisted fixed-operation variant may operate within L2; using an LLM does not itself imply L3.

![From imitation to advanced method transfer](../figures/Fig-002-From-Imitation-to-Advanced-Method-Transfer.png)

*Figure 2 (planned). Controlled relaxation expands the proposal space while validation remains mandatory at every level.*

## 7. A worked bio-inspired example

Suppose a stored source method describes an adult cat C1 jumping from a dry floor onto a stable low chair. A candidate describes adult cat C2 jumping from the same floor onto a stable low stool. Assume the subject nodes are siblings, the initial-state node is unchanged, and the target-state nodes are siblings in the declared platform perspective. The canonical operation is Jump.

The candidate passes the structural admission rule. It does not follow that C2 can safely perform the jump. Its health, jumping capacity, platform height, and landing stability may differ. A wet floor or injured limb may invalidate an otherwise plausible transfer.

A more distant subject, such as a small robot, may fail the biological classification relation while possessing an appropriate jumping mechanism. This illustrates the difference between taxonomic proximity and method-relevant proximity.

This example is illustrative only. No animal experiment is proposed as a prerequisite for the MVP. See [EX-001](../examples/EX-001-Bio-Inspired-Cat-Jumping-Transfer.md).

## 8. From isolated experiences to method clusters

An isolated successful transfer is a method-learning record. Multiple records with a declared common source or ancestor may be organized into a method cluster. A cluster records lineage, not universal mutual compatibility.

The native plane preserves source and target methods, provenance, validation scope, and residuals. Organizational planes index subject, initial state, operation, and resulting state through differential trees. The operation tree can support indexing even though operation transfer is disabled in the first kernel.

A query can retrieve compatible candidates independently across the three variable dimensions and intersect the resulting sets. The implementation must preserve candidate identity and valid field bindings: independently retrieved field values cannot be freely combined without joint compatibility checks.

This separation supports bounded retrieval without rewriting native method knowledge. See [IBMT-004](IBMT-004-Method-Clusters-and-Hierarchical-Differential-Trees.md).

## 9. The limits of hierarchical equivalence and containing

A containing relation is meaningful only relative to a declared perspective. A subclass may inherit a classification property without inheriting an operation capability. Sibling status is likewise insufficient to establish functional substitutability.

Three distinct questions must be maintained:

-   Structural relation: are the source and target connected by an allowed tree relation?
-   Contextual applicability: do the relevant preconditions and cross-field constraints appear to hold?
-   Validated applicability: does execution or independent evidence support the proposed transition within a declared scope?

A method-relevant tree may improve proposal quality, but creating a tree for every conceivable factor would introduce a perspective-explosion problem. Some factors are rare, temporary, or meaningful only in combination. Their persistence should be justified by observed reuse and validation value.

## 10. Heterogeneous SI--LLM extension

An LLM can serve as an on-demand contextual evaluator and as an independent second proposal provider. Both roles are useful but should be distinguished experimentally.

In the evaluator role, the LLM examines an SI candidate for missing conditions, contradictory assumptions, and possible failure modes. In the independent role, it receives the same task and fixed-operation constraint without seeing the SI candidate list, and generates its own candidates.

Let C_SI and C_LLM be normalized candidate sets. Their intersection identifies shared proposals; their directional differences identify proposals unique to each mechanism. Agreement is not proof, and disagreement is not evidence that either mechanism is superior. Independent generation is a procedural property, not a guarantee of statistically independent errors.

LLM-only candidates outside the tree rule retain a distinct admission provenance. They must not be relabeled as SI-conforming proposals. They may enter a separate exploratory validation queue if they satisfy the shared task and operation constraints.

Validated unique candidates and confirmed failure explanations may reveal missing perspectives or inadequate relations. Repeated useful contextual factors can become candidates for persistent organization. This is a proposed learning mechanism, not an established result.

See [IBMT-006](IBMT-006-Heterogeneous-SI-LLM-Dual-Plane-Method-Transfer.md).

## 11. A digital worked example: binary search

Consider a stored method that searches an ascending integer array for a target and returns a matching index or a not-found result. A proposed transfer applies the same canonical binary-search operation to an ascending timestamp array.

The representation must preserve the comparator contract, sortedness under that comparator, index semantics, and termination behavior. Timestamp representation alone does not establish these conditions. A target array sorted under a different comparator, or containing values for which comparisons are inconsistent, provides a counterexample.

A minimal digital lab can generate bounded arrays, run the transferred implementation, and compare its result against a linear-search oracle. Duplicate elements require an explicit contract: any matching index and the first matching index are different postconditions.

The transfer may amount to reuse of a known generic algorithm rather than invention of a new algorithm. It still tests whether the system can discover, justify, and validate a previously unstored applicability relation. Novelty must be measured relative to the declared method library, not claimed as novelty to computer science.

See [EX-002](../examples/EX-002-Binary-Search-Method-Transfer-Lab.md).

## 12. Proposal generation is not completed learning

The minimum learning closure is:

``` text
Stored method → candidate generation → structural admission
    → execution or independent verification → evidence and residual
    → scoped method archive → subsequent retrieval
```

A candidate can be rejected structurally, admitted for testing, validated within a stated scope, falsified, or left inconclusive. Failure to execute due to missing resources is not equivalent to falsification. A finite test suite does not prove universal correctness.

A learning record should preserve the source, target, changed fields, relation witnesses, operation identity, assumptions, execution environment, validation protocol, result, and residuals. Failed transfers should remain available as scoped negative evidence rather than being silently deleted.

The proposed kernel supplies the proposal-generation function within the broader DGML-IFL learning closure. It does not replace execution planning, validation, or iterative falsification.

## 13. From learning methods to learning transfer operators

Repeated validated transfers may reveal recurring patterns: a certain state substitution is safe under a specific precondition, a certain subject capability is more informative than taxonomic identity, or a certain operation admits a broader class of input representations.

Such patterns can be proposed as reusable transfer operators. A transfer operator must declare its input scope, preserved invariants, permitted changes, evidence, and known counterexamples. It should be evaluated on held-out tasks before being promoted into persistent method knowledge.

CCC and MDT structures are candidate mechanisms for organizing recurring relationships and multi-dimensional dependencies in the broader SI research program. Their automatic emergence from transfer experience is an open hypothesis, not a requirement for the first implementation.

The important distinction is between growth in the number of stored methods and growth in the ability to generate useful methods. The former does not establish the latter. Evidence for the latter requires improved performance on subsequent tasks under comparable budgets.

See [IBMT-007](IBMT-007-Growing-Transfer-Intelligence-CCC-and-MDT.md).

## 14. Digital-first research strategy

Method learning need not wait for comprehensive understanding of the physical world. Digital computation offers controllable inputs, executable operations, reproducible environments, and independent checks for many bounded tasks.

The first IBMT experiments should therefore use small computational problem families, with explicit contracts and inexpensive validation. Formal reasoning can provide another experimental domain when proof checking is available. Robotics and everyday activities require additional execution, observation, and domain-specific validation interfaces.

Digital success would establish only the tested digital capability. Transfer to embodied or open-world domains requires separate evidence. The strategic hypothesis is developed in [IBMT-009](IBMT-009-Digital-First-Method-Learning-Hypothesis.md).

## 15. Minimal experimental program

The first experiment should freeze a small source library, manually constructed trees, operation identifiers, held-out target tasks, and validation protocols. Compare exact matching, hierarchical transfer, and unconstrained substitution under a common candidate and validation budget. A later experiment adds LLM-only, SI-plus-LLM evaluation, and independent dual-plane generation.

Report at least the number of admitted candidates, validated candidates, invalid candidates, inconclusive outcomes, unique valid candidates, coverage over the declared target universe, and generation and validation costs. Where the full valid target universe is unknown, report observed yield rather than claiming exhaustive recall.

Separate development tasks from held-out tasks. Tree construction and operator learning must not use held-out answers. Include deliberately incompatible field combinations and cases in which the correct method is outside the tree neighborhood. For growth experiments, compare a frozen kernel against an updated kernel on subsequent unseen tasks.

No experimental results are claimed in this paper. See the [validation roadmap](../research/MVP-VALIDATION-ROADMAP.md).

## 16. Research boundaries and related directions

IBMT overlaps conceptually with analogical reasoning, case-based reasoning, imitation learning, transfer learning, program synthesis, and meta-learning. Its proposed emphasis is explicit field-level relaxation, traceable hierarchical admission, and evidence-driven growth of transfer structures. A systematic literature review is required before claims of novelty or comparative advantage can be made.

The framework does not establish a biological mechanism of imitation, a universal equivalence metric, a complete method generator, or a path guaranteed to reach AGI. The initial kernel intentionally excludes operation substitution, arbitrary composition, automatic tree discovery, and learned scoring. These remain extensions.

## 17. Conclusion

Imitation provides a computationally modest starting point for explicit method learning. By relaxing declared equivalence constraints in a controlled manner while preserving operation identity, IBMT constructs a bounded family of hierarchical transfer proposals. The value of these proposals must be established through independent validation, not inferred from hierarchy alone.

The research direction is deliberately incremental: begin with a small kernel, expose its residuals, introduce complementary LLM intelligence where useful, and investigate whether validated experiences can improve future transfer operators. Digital environments offer a practical first laboratory for this progression.

The long-term question is not merely how to reproduce more methods, but whether the ability to learn methods can itself become an object of learning.

------------------------------------------------------------------------

**Navigation:** [Grand architecture](IBMT-001-Grand-Architecture-and-Research-Thesis.md) · [Next: Subject-SOS](IBMT-003-Subject-SOS-Method-Representation.md) · [Core algorithm](IBMT-005-Hierarchical-Method-Transfer-MVP-Algorithm.md)

**Repository note:** Relative links and the figure reference follow the approved repository plan; some targets may not yet exist during initial manuscript generation.
