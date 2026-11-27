# IBMT-006 --- Heterogeneous SI--LLM Dual-Plane Method Transfer

## Independent Proposal Generation, Contextual Perspectives, and Decision Depth

**Research program:** Imitation-Based Method Transfer (IBMT) --- Research Project No. 100\
**Authors:** Sizhe Tan & GPT-Obot\
**Version:** v0.1.0\
**Research date:** 2026-11-26\
**Status:** Specification-first research proposal; implementation and empirical validation pending\
**License:** Apache-2.0

## Abstract

Hierarchical method transfer provides a low-entry-cost mechanism for generating method proposals from existing method knowledge. Its structural admission rule, however, cannot fully represent the many interacting factors that determine practical applicability. Building a persistent differential tree for every potentially relevant perspective would create substantial organizational and maintenance costs. This paper proposes Heterogeneous Dual-Plane Method Transfer (HDPMT), in which Structural Intelligence (SI) and a large language model (LLM) act as distinct proposal-generation mechanisms over a common Subject-SOS contract. The LLM can additionally evaluate contextual applicability on demand, identify residuals, and suggest new organizational perspectives. Candidate intersections, differences, and contradictions become inputs to validation and iterative falsification rather than substitutes for evidence. The pure SI kernel remains independently executable, and both planes retain the fixed-Operation constraint in the initial MVP. We describe a fusion protocol, evidence boundaries, comparative experiments, and a possible pathway from transient LLM judgments to validated persistent structures. The objective is to investigate whether heterogeneous search can increase decision depth without requiring exhaustive prior organization of method knowledge. No empirical superiority or autonomous structural growth is claimed.

**Keywords:** method learning, hierarchical transfer, Structural Intelligence, LLM, differential trees, contextual equivalence, residual localization, dual-plane intelligence, digital-first learning.

## 1. Research motivation

IBMT begins with a deliberately restricted algorithm: imitate or transfer an existing method by relaxing selected equivalence constraints while preserving the Operation. The resulting kernel is inexpensive to specify, inspect, and test. Its simplicity is an advantage, not a defect to be eliminated through premature generalization.

Nevertheless, practical transfer depends on more than a subject's taxonomic position or the hierarchical proximity of two states. A method may transfer between distant categories because they share an operational capability, while two closely related entities may differ in a decisive precondition. A hierarchy captures a selected perspective; it does not automatically capture all perspectives relevant to a method.

The central question is therefore whether a heterogeneous intelligence mechanism can supply contextual breadth without forcing SI to maintain an exhaustive collection of hierarchies. HDPMT investigates two complementary answers: contextual LLM evaluation of SI proposals and independent LLM generation of alternative proposals.

The term *plane* denotes a logically distinct organization and proposal mechanism, not a claim about neural anatomy or statistical independence. HDPMT is an extension of IBMT, not a replacement for its core kernel.

![SI--LLM dual-plane method transfer](../figures/Fig-006-SI-LLM-Dual-Plane-Method-Transfer.png)

## 2. The unchanged SI baseline

Let a complete method record be

$$M=(S,A,O,B),$$

where $S$ is the subject, $A$ the initial state, $O$ the Operation, and $B$ the resulting or intended state. Partial records are permitted by the representation described in IBMT-003, but missing information must not silently satisfy a structural predicate.

For a source method $M_1$ and a candidate $M_2$, the core admission predicate is

$$H(M_1,M_2)=[O_1=O_2]\land R_S(S_1,S_2)\land R_A(A_1,A_2)\land R_B(B_1,B_2).$$

For each selected, versioned differential tree, $R_T(x,y)$ admits identity, direct siblinghood, or the directed descendant relation from source to target. This relation is not necessarily symmetric or transitive. In particular, it is not a mathematical equivalence relation merely because the research program uses the term Hierarchical Equivalence/Containing.

The Operation identity includes its declared semantic contract and version. Matching a natural-language label is insufficient. The Operation tree may support indexing but does not authorize Operation substitution in this MVP.

The baseline emits structural proposals with relation witnesses. It does not prove practical feasibility. The hybrid mechanism must not change this baseline's predicate, tree snapshots, or results during a comparative run.

## 3. The multi-factor limitation

Consider the illustrative source method: an adult cat jumps from a dry floor to a chair. A second adult cat may be a close sibling in a subject hierarchy, yet an injured leg can make the transfer inappropriate. A quadruped robot may be distant in a biological hierarchy but possess relevant jumping capabilities. A slippery floor can invalidate a proposal even when the subject and destination remain unchanged.

These are conceptual examples, not instructions to conduct animal experiments. They demonstrate the distinction between taxonomic proximity and operational applicability.

  ------------------------------------------------------------------------------------------------------------------------
  Factor                  Structural representation                   Contextual question
  ----------------------- ------------------------------------------- ----------------------------------------------------
  Subject type            Cat or robot hierarchy                      Does the subject possess the necessary capability?

  Subject condition       Optional health or capability perspective   Is that capability available now?

  Initial state           Surface or location hierarchy               Is traction sufficient?

  Target state            Destination hierarchy                       Is the height and stability compatible?

  Joint constraints       Cross-field residual                        Do the conditions hold together?
  ------------------------------------------------------------------------------------------------------------------------

Independent field relations cannot generally establish joint compatibility. A valid source-to-target relation in each tree may still produce an invalid combination. This is the Cross-Dimensional Compatibility Residual identified in IBMT-005.

## 4. Perspective explosion and selective organization

One response is to build more trees: biological classification, capability, surface friction, height, stability, health, and their combinations. This can improve retrieval when the perspectives are stable and repeatedly useful. It can also create a maintenance burden, conflicting classifications, and combinatorial growth in context-specific views.

HDPMT proposes a selective organization principle:

> Persist perspectives that demonstrate recurring computational value; discover other perspectives on demand, and retain their evidence before considering promotion.

An LLM may identify a relevant factor without a dedicated persistent tree. Its response is a hypothesis or rationale, not a verified property of the world. A proposed factor may be irrelevant, hallucinated, or impossible to observe. Such uncertainty must remain explicit.

The goal is not to eliminate trees or assume that LLM inference is cheaper. The trade-off includes tree construction, maintenance, inference, latency, validation, and reuse costs.

## 5. Three roles of the LLM

### 5.1 Contextual evaluator

Given an SI proposal and its witnesses, the LLM identifies missing preconditions, contextual incompatibilities, alternative interpretations, and possible tests. This is a serial augmentation mode. It may recommend validation, abstention, or rejection under a specified policy, but it cannot rewrite the structural witness.

### 5.2 Independent second proposal provider

Given the task, shared source-method snapshot, target constraints, and fixed Operation contract, the LLM generates its own candidates without seeing SI's candidate list. This allows it to explore associations not represented in the current trees. Independence here is procedural: the branches may still share knowledge, biases, and failure modes.

### 5.3 Organizational discovery provider

Across tasks, recurring LLM-identified factors and validated discrepancies may motivate new persistent perspectives, relation constraints, CCC or MDT structures, or reusable transfer operators. This is a later research direction. A single plausible LLM explanation is insufficient for promotion.

## 6. Architecture and coupling boundary

``` mermaid
flowchart TD
    T[Task and frozen source knowledge] --> S[SI structural proposal plane]
    T --> L[LLM independent proposal plane]
    S --> F[Canonical candidate fusion]
    L --> F
    F --> E[Contextual evaluation and residuals]
    E --> V[Independent execution and validation]
    V --> R[Evidence archive and localization]
    R --> P[Governed perspective or operator update]
    P --> T
```

The native method records remain the authoritative source of stored method knowledge. The SI plane uses explicit organizational projections; the LLM plane uses contextual inference and implicit knowledge. Neither branch is authorized to overwrite the native records. They couple through candidate normalization, comparison, and evidence aggregation. The optional serial evaluator runs after independent generation has been captured, so that its influence can be measured separately.

This design is consistent with the MES-SI and Multi-Plane research principle that heterogeneous organizational mechanisms may remain independent until response aggregation. It does not require implementing Mountain-Echo Search or a distributed calling mechanism in the first MVP.

## 7. Common task and proposal contracts

Both planes receive the same task identifier, source-method snapshot, Operation identity, target constraints, domain context, and proposal budget. The SI branch additionally needs its explicit tree snapshot; the LLM branch receives the common semantic information, not the SI branch's results. Any differences in available information must be recorded as experimental conditions.

An illustrative response record is:

``` json
{
  "task_id": "T-001",
  "source_method_id": "M-001",
  "candidate": {
    "subject": "generic_search_program",
    "state_a": "sorted_timestamp_array_with_query",
    "operation": "binary_search@1",
    "state_b": "matching_index_or_not_found"
  },
  "origin": "LLM",
  "structural_status": "NOT_EVALUATED",
  "rationale": "The comparator may preserve the required ordering contract.",
  "assumptions": ["array sorted under the same comparator"],
  "residuals": ["timestamp normalization not established"],
  "proposed_tests": ["compare result with linear search"],
  "validation_status": "UNTESTED"
}
```

This is an illustrative interface, not the normative schema. SPEC-004 will define serialization and conformance. Candidate identity includes normalized Subject-SOS bindings, Operation contract, and material execution constraints. Source lineage and branch-specific rationales remain separately recorded even when two candidates are merged.

## 8. Candidate admission and status separation

A critical distinction is required to preserve the meaning of the pure SI algorithm. An LLM-only candidate outside the trees is not automatically a Formal Transfer Proposal under the IBMT-005 structural rule.

  Status dimension       Example values
  ---------------------- ----------------------------------------------
  Schema                 WELL_FORMED, MALFORMED, UNRESOLVED
  Structural admission   PASS, FAIL, UNKNOWN, NOT_EVALUATED
  Hybrid admission       ELIGIBLE_FOR_VALIDATION, DEFERRED, REJECTED
  Validation             UNTESTED, INCONCLUSIVE, VALIDATED, FALSIFIED

A structurally failing candidate can still be eligible for hybrid validation if its Operation is unchanged, its bindings are meaningful, and domain safety and resource requirements are met. Its structural failure is retained as a residual. Conversely, a structurally passing candidate may be deferred because a necessary execution condition is missing.

Operation mismatch is a hard rejection for this MVP, not a residual that an LLM can waive. A validated hybrid candidate does not retroactively pass the original tree predicate. A later tree update creates a new version and a new evaluation.

## 9. Candidate-set calculus

Let $C_{SI}$ and $C_{LLM}$ denote normalized, well-formed candidate sets produced within the fixed Operation contract. Candidate equality must be established through canonical bindings or a documented equivalence procedure, not embedding similarity alone.

$$C_{both}=C_{SI}\cap C_{LLM}$$ $$C_{SI-only}=C_{SI}\setminus C_{LLM}$$ $$C_{LLM-only}=C_{LLM}\setminus C_{SI}$$

The intersection indicates shared discovery, not independent proof. The differences indicate distinct search outcomes, not automatically errors. An LLM-only proposal may reveal a structural omission, an exhausted SI budget, or an invalid suggestion. An SI-only proposal may reflect explicit knowledge unavailable to the LLM, prompt sensitivity, or ordinary search truncation.

For every region, validation is necessary before drawing conclusions about comparative advantage. Preserve disagreements about preconditions even when the canonical candidate is identical. If semantic identity cannot be resolved, retain separate candidates linked by a possible-duplicate relation rather than forcing a merge.

## 10. Fusion without premature scoring

The initial fusion mechanism is set-based and provenance-preserving. It does not require a weighted confidence formula.

``` text
function dual_plane_transfer(task, snapshot, budget):
    assert fixed_operation_contract(task)
    si_raw  = SI.propose(task, snapshot, budget.si)
    llm_raw = LLM.propose(task, snapshot.common_view, budget.llm)
    si  = normalize_and_check(si_raw, task)
    llm = normalize_and_check(llm_raw, task)
    archive_rejected_and_unresolved(si, llm)
    merged = union_by_canonical_identity(si.eligible, llm.eligible)
    for candidate in merged:
        preserve_all_origins_and_lineage(candidate)
        candidate.structural_status = SI.check(candidate, snapshot)
        candidate.residuals += compare_rationales(candidate)
        candidate.hybrid_status = check_validation_eligibility(candidate)
    return merged, partition_by_origin(merged)
```

The LLM call is independent of the SI result even if the implementation executes the calls sequentially. A deterministic validation allocation policy should be declared before results are observed. For example, a bounded round-robin across the three origin regions can prevent a large branch from consuming the entire validation budget. Such a policy is an experimental default, not an optimal decision rule.

Advanced scoring, confidence calibration, and adaptive validation scheduling are deferred to EXT-004.

## 11. Decision depth as a measurable research objective

Decision depth is not simply the number of proposed methods. It denotes the ability to consider distinct feasible alternatives, identify their conditions and failure modes, and choose informative validation actions under limited resources.

A second provider may increase breadth but also produce duplicates, false positives, or expensive tests. The useful quantity is incremental validated value at a comparable total budget. Candidate diversity must be measured semantically, not by counting paraphrases.

For a task with a known finite feasible set $G$, define coverage as $|C\cap G|/|G|$. For open-ended tasks where $G$ is unknown, report validated yield and explicitly label coverage as unmeasurable. Report the number of validated unique candidates from each origin region, validation cost, inference cost, elapsed time, and unresolved outcomes. Do not count untested candidates as failures or successes.

## 12. Residual-first learning

A validated discrepancy becomes a research input. The localization process asks which mechanism failed to discover or assess a candidate and why.

  --------------------------------------------------------------------------------------------------
  Residual class          Possible cause                       Follow-up
  ----------------------- ------------------------------------ -------------------------------------
  Structural omission     Missing node or relation             Inspect tree and source coverage

  Perspective mismatch    Taxonomy unrelated to Operation      Propose method-relevant perspective

  Joint incompatibility   Individually valid fields conflict   Test cross-field precondition

  LLM omission            Prompt or retrieval limitation       Repeat controlled generation

  LLM fabrication         Unsupported capability or fact       Require independent evidence

  Budget residual         Search truncated                     Compare under controlled expansion

  Identity residual       Ambiguous canonical mapping          Resolve types and semantic contract

  Validation residual     Inadequate oracle or test            Improve test or retain uncertainty
  --------------------------------------------------------------------------------------------------

The attribution itself is a hypothesis until supported by evidence. A candidate missing from SI is not sufficient proof of a missing tree. It may have been excluded by a legitimate constraint or budget.

## 13. Perspective lifecycle and structural growth

![Perspective lifecycle and growing intelligence](../figures/Fig-007-Perspective-Lifecycle-and-Growing-Intelligence.png)

Three lifecycle states are proposed: persistent perspectives used by explicit organization; on-demand perspectives generated for a particular task; and emerging perspectives supported by recurring evidence but not yet promoted.

Promotion requires a documented operational definition, observable or computable features, repeated validation across distinct tasks, comparison with existing perspectives, and a maintenance-cost assessment. Evaluate proposed changes on held-out tasks to reduce overfitting. Version every update and retain rollback capability.

The longer-term hypothesis is that recurring successful transfer patterns may be abstracted into CCC, MDT, or other reusable transfer operators. These structures should be learned from validated transfer histories rather than from LLM confidence alone. Their precise update algorithms belong to IBMT-007 and later specifications. No automatic promotion mechanism is required in the initial MVP.

## 14. Digital-first worked example

Use binary search over a sorted integer array as the stored source method. The Operation contract specifies a finite indexed sequence, a consistent comparator, and a defined result policy for duplicates and missing values.

An SI tree organized by data type might propose sorted floating-point arrays and reject timestamp arrays outside its known subtree. An LLM might independently propose timestamps and strings, conditional on compatible comparison semantics. It might also warn that NaN or inconsistent timezone normalization can violate ordering assumptions.

These outcomes are illustrative, not observed model outputs. Construct the actual task set with positive and negative cases, including empty arrays, duplicates, unsorted input, incompatible comparators, and missing targets. Use a separately implemented linear-search oracle under the same equality and result policy, plus explicit precondition checks. A test pass supports the tested contract and cases; it is not a universal proof.

A validated timestamp transfer outside the original tree could motivate an emerging perspective organized by ordered-search capability rather than data type. Test that perspective on held-out types before promoting it. The learning result is not merely another search implementation: it may be a better structural criterion for future method transfer.

## 15. Comparative experimental design

EX-006 should compare five arms:

  Arm   Mechanism
  ----- ------------------------------------------------------
  A     Exact matching / imitation
  B     Pure SI hierarchical transfer
  C     Independent LLM transfer
  D     SI generation followed by LLM contextual evaluation
  E     Independent SI and LLM generation followed by fusion

Freeze source knowledge, task constraints, Operation contracts, tree versions, validation oracles, and evaluation splits. Report both matched-candidate-budget and matched-total-cost comparisons where feasible. Record LLM model identifier, prompt version, sampling settings, repetitions, token usage, and tool access. Disable external retrieval unless explicitly part of a separate experimental condition.

Use held-out target tasks, not merely variations used to design the trees or prompts. Include cases with no feasible transfer. Separate discovery from evaluation and prevent oracle answers from entering proposal prompts. Repeat stochastic arms and report variability; deterministic SI runs should be reproducible under identical snapshots.

Measure validated unique yield, invalid candidate rate among conclusively tested candidates, unresolved rate, coverage where a reference set exists, cost per validated unique method, and residual localization quality. For localization, use injected known defects where possible and independently review explanations for open-ended cases.

## 16. Testable hypotheses and falsification

-   **HD-01 --- Complementarity:** each independent plane can discover valid candidates omitted by the other under a controlled budget. Weaken or reject the claim for the tested domain if unique validated yield is consistently negligible.
-   **HD-02 --- Decision depth:** dual-plane fusion improves validated yield or useful failure-mode discovery at comparable total cost. Reject the advantage if additional candidates only increase duplication or validation burden.
-   **HD-03 --- Contextual evaluation:** LLM evaluation identifies meaningful missing preconditions beyond the tree predicate. Compare against explicit rule checks and measure false warnings as well as true discoveries.
-   **HD-04 --- Selective organization:** on-demand perspectives can reduce persistent organization costs without unacceptable losses in validated yield. Include inference and maintenance costs over repeated tasks.
-   **HD-05 --- Structural relay:** evidence-backed perspective promotion improves held-out transfer performance relative to the frozen original tree. Reject updates that merely fit the discovery cases.

These hypotheses refine the repository-level hypotheses H-004 through H-007 and H-009; they do not replace their identifiers. No experiment has yet been run for this paper.

## 17. MVP conformance and failure handling

The following checks should precede runtime evaluation:

1.  The SI branch reproduces the standalone kernel on the same inputs.
2.  Both branches enforce the identical Operation contract.
3.  The independent LLM prompt contains no SI candidate output.
4.  Unknown bindings do not become implicit wildcards.
5.  Canonical duplicates merge without losing provenance.
6.  Contradictory rationales remain visible after merging.
7.  LLM-only candidates outside the tree retain their structural status.
8.  Agreement does not automatically set validation to VALIDATED.
9.  Malformed responses and timeouts produce explicit failure records.
10. Validation budgets and stopping conditions are enforced.
11. Evidence links identify the tested candidate and execution context.
12. Structural updates cannot mutate frozen experimental snapshots.

If the LLM is unavailable, the pure SI path remains operational and the run is marked as degraded, not as a completed dual-plane comparison. If the SI index is unavailable, LLM proposals may be retained as unverified hybrid candidates, but no structural admission claim is made. Generated code must execute in a restricted environment with resource limits and independent tests. Physical execution requires domain-specific safety controls and is outside this MVP.

## 18. Research lineage and scope

HDPMT connects CEVI's contextual equivalence and validation boundaries, UTN's type and localization concerns, MET's method transfer, DGML-IFL's proposal--execution--falsification loop, and MES-SI's horizontal discovery. The Multi-Plane extension motivates independent organizational mechanisms, while the method-learning Relay Pieces motivate grammar constraints and on-demand servo behavior. ISGFTR motivates investigating how observable LLM performance might be relayed into explicit SI knowledge.

These connections are internal research lineage, not evidence of empirical effectiveness. Relevant external comparison areas include analogical reasoning, case-based reasoning, neuro-symbolic systems, retrieval-augmented generation, ensemble decision systems, and program synthesis. A systematic literature comparison is deferred to the repository's related-work document. No novelty priority is asserted here.

## 19. Conclusion

The core IBMT algorithm is valuable precisely because it can remain small. Its limitations need not be addressed by expanding every differential tree or embedding every contextual judgment into a persistent structure. An LLM can provide an independent second proposal path, identify on-demand perspectives, and expose residuals that explicit organization misses. SI can contribute traceable constraints, reproducible search, and durable knowledge organization.

The research opportunity lies in the heterogeneous relationship between the two mechanisms, not in assuming that either is universally superior. Candidate agreement and disagreement become useful only through independent validation, localization, and governed relay.

The first engineering objective is a bounded digital experiment. The longer-term objective is to investigate whether validated transfer experience can progressively improve the structures that generate future transfers. Method learning may thereby become a mechanism for learning how to learn methods, without requiring exhaustive world understanding in advance.

## Repository navigation

-   [IBMT-001 --- Grand Architecture and Research Thesis](IBMT-001-Grand-Architecture-and-Research-Thesis.md)
-   [IBMT-004 --- Method Clusters and Hierarchical Differential Trees](IBMT-004-Method-Clusters-and-Hierarchical-Differential-Trees.md)
-   [IBMT-005 --- Hierarchical Method Transfer MVP Algorithm](IBMT-005-Hierarchical-Method-Transfer-MVP-Algorithm.md)
-   [IBMT-007 --- Growing Transfer Intelligence](IBMT-007-Growing-Transfer-Intelligence-CCC-and-MDT.md)
-   [SPEC-004 --- SI--LLM Dual Plane and Candidate Fusion](../specs/SPEC-004-SI-LLM-Dual-Plane-and-Candidate-Fusion.md)
-   [EX-006 --- Comparative Lab](../examples/EX-006-SI-LLM-Dual-Plane-Comparative-Lab.md)
-   [EXT-002 --- Perspective Lifecycle](../extensions/EXT-002-Perspective-Lifecycle-and-On-Demand-LLM.md)
-   [EXT-004 --- Scoring and Decision Depth](../extensions/EXT-004-Method-Transfer-Scoring-and-Decision-Depth.md)
-   [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

*Planned relative links and figures become available as the repository is assembled.*
