# IBMT — Claims and Evidence

**Imitation-Based Method Transfer**  
**Research Project No. 100 | v0.1.0 | Research governance**  
**Authors:** Sizhe Tan & GPT-Obot  
**Research initiation:** 2026-11-26  
**Status:** Specification-first research; bounded reference fixtures; integrated runtime and comparative validation pending.

## 1. Purpose and central thesis

IBMT investigates whether intelligence can grow from imitation through controlled relaxation of equivalence constraints, validated method transfer, and the accumulation of reusable transfer operators. Its digital-first hypothesis is that initial breakthroughs in method learning may occur in controllable, executable and verifiable digital environments without requiring comprehensive understanding of the physical world.

This document separates what the project defines, what its fixtures demonstrate, what remains empirically testable, and what constitutes a long-term research vision. It is not a declaration of achieved autonomous method learning, general intelligence, biological fidelity or superiority over existing methods.

The primary architecture is described in [IBMT-001](../papers/IBMT-001-Grand-Architecture-and-Research-Thesis.md). The fixed-operation algorithm is specified in [SPEC-003](../specs/SPEC-003-Hierarchical-Transfer-Kernel.md). This register does not amend those contracts.

## 2. Claim classes and evidence levels

| Class | Meaning | Appropriate support |
|---|---|---|
| DEF | Definition or normative design choice | Explicit contract and consistency review |
| PROP | Mathematical or logical consequence | Derivation under stated assumptions |
| FIX | Bounded executable observation | Reproducible fixture, expected and observed results |
| HYP | Empirical research hypothesis | Predeclared comparative experiment |
| VIS | Long-term research objective | Milestones, not a claim of achievement |

Evidence levels are descriptive, not additive scores:

- E0: rationale or illustrative example only.
- E1: explicit specification or analytical derivation; not runtime evidence.
- E2: executable finite fixture with recorded checks.
- E3: integrated implementation with conformance and independent validation.
- E4: controlled comparative experiment on held-out tasks under declared budgets.
- E5: independent replication or qualified cross-domain evidence.

A claim may have several supporting artifacts. Its strongest evidence must be relevant to that exact claim. An E2 fixture supporting an admission rule cannot elevate an empirical growth hypothesis to E2 proof of growth. No E3–E5 achievement is asserted in this release.

## 3. Structural claims register

The identifiers below are stable local identifiers for this document. The companion structural registry should cross-reference them rather than silently redefine them.

| ID | Claim | Class | Support | Boundary |
|---|---|---|---|---|
| C-001 | A method can be represented as Subject-SOS: (S,A,O,B), with O mandatory and at least one other constrained field. | DEF | E1; SPEC-001 | Partial records are not executable methods. |
| C-002 | Unknown, unspecified and unconstrained bindings are distinct. | DEF | E1; SPEC-001 | None is an automatic wildcard. |
| C-003 | Exact imitation is the all-SAME special case of the fixed-operation admission relation. | PROP | E1; SPEC-003 | Conditional on complete resolved records and all other gates. |
| C-004 | Same, sibling and directional descendant relations can define a bounded structural candidate space. | DEF/FIX | E1–E2; SPEC-002/003, EX-001/005 | Not semantic equivalence or a guarantee of applicability. |
| C-005 | Structural admission and joint compatibility are distinct obligations. | DEF/FIX | E1–E2; EX-002/005 | Fixture constraints are authored, not automatically learned. |
| C-006 | Independent validation must remain separate from proposal generation. | DEF/FIX | E1–E2; SPEC-005, EX-002/003/004 | Oracle independence is scoped to implementation logic, not necessarily independent authorship. |
| C-007 | SI and LLM proposals can be fused while preserving origin and implementation variants. | DEF/FIX | E1–E2; SPEC-004, EX-006 | Replay uses authored outputs, not live models. |
| C-008 | Unresolved constraints and exhausted budgets must not be treated as negative evidence. | DEF/FIX | E1–E2; SPEC-003/005, EX-005, EXT-003 | Full runtime accounting pending. |
| C-009 | Residuals can be recorded and routed toward candidate CCC, MDT, perspective or operator updates. | DEF | E1; SPEC-006 | Causal localization and qualification remain separate. |
| C-010 | Operation similarity may retrieve candidates but cannot replace directional contract checks. | DEF/FIX | E1–E2; EXT-001 | Extension only; fixed-operation MVP unchanged. |
| C-011 | Perspective materialization can be governed by evidence, reuse and maintenance costs. | DEF/FIX | E1–E2; EXT-002 | Synthetic thresholds, no measured economic advantage. |
| C-012 | Organizational planes can preserve distinct witnesses while resolving common native references. | DEF/FIX | E1–E2; EXT-003 | No distributed Mountain-Echo implementation. |
| C-013 | Scoring can prioritize investigation without overriding hard admission or validation gates. | DEF/FIX | E1–E2; EXT-004 | Synthetic decision policy, not calibrated confidence. |
| C-014 | Domain-specific grounding and execution authorization are separate from method transfer. | DEF/FIX | E1–E2; EX-005, EXT-005 | No physical authorization or robot trial. |

## 4. Formal scope of the core proposition

For complete resolved source and target methods, let R(x,y) mean SAME, SIBLING or DESCENDANT(target y, source x) in the pinned role tree and perspective. With a fixed operation, the structural predicate is

`R(S1,S2) AND R(A1,A2) AND R(B1,B2)`.

The full gate also requires source eligibility, task scope, operation identity, and hard joint compatibility. A known FAIL dominates UNRESOLVED; all obligations must pass for formal admission. Exact imitation is the all-SAME path, while a nontrivial transfer changes at least one field. This is a consequence of the defined predicate, not evidence that imitation is biologically implemented this way.

Sibling relations need not be transitive. Descendant relations are directional. Neither relation establishes substitutability. Missing tree mappings are unresolved even when a textual label appears identical. An admitted tuple is a proposal, not a validated method.

## 5. Executable evidence inventory

The following inventory refers to the reference scripts embedded in the repository documents. Counts describe finite fixture cases, not independent statistical observations. The scripts were replayed during preparation of this register; the replay is a local reproducibility check, not an independent replication.

| Evidence ID | Artifact | Observed or checked scope | What it does not establish |
|---|---|---|---|
| EV-001 | [EX-001](../examples/EX-001-Bio-Inspired-Cat-Jumping-Transfer.md) | 36 raw tuples, 18 structural tuples, one imitation; abstract capability oracle checks | Animal biomechanics, observed animal learning, full tree traversal |
| EV-002 | [EX-002](../examples/EX-002-Binary-Search-Method-Transfer-Lab.md) | 100 raw/structural tuples, four joint-admitted; 12 valid cases, three invalid inputs; arbitrary-match mutant exposed | Novel binary search, end-to-end kernel, speedup |
| EV-003 | [EX-003](../examples/EX-003-AI-Coding-and-Executable-Method-Learning-Lab.md) | 121 finite event sequences, source/target checks, composite identity example, three defects | Autonomous code or operator discovery |
| EV-004 | [EX-004](../examples/EX-004-Formal-Reasoning-and-Proof-Method-Transfer-Lab.md) | 1,152 finite entailment comparisons, proof replay/countermodels, four malformed proofs | General first-order reasoning or automatic grounding discovery |
| EV-005 | [EX-005](../examples/EX-005-Robotic-Grasping-and-Action-Transfer.md) | 54 raw, 36 structural, 17 admitted symbolic cases; three defects rejected | Physical grasp success, dynamics or hardware validation |
| EV-006 | [EX-006](../examples/EX-006-SI-LLM-Dual-Plane-Comparative-Lab.md) | 341 inputs, six implementation variants, six replay arms; provenance and budget checks | Real SI–LLM complementarity or six distinct semantic methods |
| EV-007 | [EXT-001](../extensions/EXT-001-Beyond-Fixed-Operation-Transfer.md) | 560 first/last-match comparisons and contract examples | General operation synthesis or composition proof |
| EV-008 | [EXT-002](../extensions/EXT-002-Perspective-Lifecycle-and-On-Demand-LLM.md) | Ten synthetic lifecycle assertions | Autonomous perspective discovery or measured savings |
| EV-009 | [EXT-003](../extensions/EXT-003-Multi-Plane-Organizational-Method-Transfer.md) | 1,023 comparisons across three admitted variants; fusion, unknown and truncation checks | Distributed search performance or new semantic methods |
| EV-010 | [EXT-004](../extensions/EXT-004-Method-Transfer-Scoring-and-Decision-Depth.md) | 48 synthetic budget/outcome/policy runs | Learned policy superiority or calibrated probabilities |
| EV-011 | [EXT-005](../extensions/EXT-005-From-Digital-Method-Learning-to-Embodied-Intelligence.md) | 486 symbolic readiness combinations | Physical safety, execution authorization or transfer success |

Do not sum these counts into a single experiment size. Some fixtures reuse the same method family, cases, authorship and assumptions. Passing assertions demonstrate consistency with a bounded test contract, not the correctness of every possible implementation.

## 6. Evidence that challenges or limits the thesis

Negative and mixed observations are first-class research assets:

- EX-002: a binary search returning an arbitrary matching index violates the first-match contract even though it finds the correct value.
- EX-003: whole-object equality and incomplete composite keys fail task-specific identity; a representation may also be incompatible with hashing.
- EX-004: separately valid premises cannot be combined across inconsistent variable bindings.
- EX-005: known physical-model incompatibilities and unknown properties must remain distinguishable; normal symbolic execution is largely guaranteed by construction.
- EX-006: fusion increases candidate coverage but does not improve the number of validated variants over SI alone at the three-variant budget. A broader unconstrained catalog can eventually match the valid-variant count.
- EXT-004: shared probing yields value 6 rather than 5 when the probe succeeds at budget 3, but yields zero when it fails or remains unresolved. No outcome probabilities are measured.
- EXT-005: only one of 486 constructed readiness combinations is review-ready. This is combinatorics, not a physical risk estimate.

The recurring pattern of individually acceptable conditions failing jointly motivates CCC and MDT research. It does not establish that any particular learned CCC or MDT representation improves future discovery.

## 7. Testable hypotheses and disconfirmation

The following map anticipates the companion TESTABLE-HYPOTHESES document. H-001 is a definitional check rather than an empirical hypothesis.

| ID | Proposed claim | Current status | Disconfirming or limiting result |
|---|---|---|---|
| H-001 | Imitation is a special case of the kernel. | Defined; E1 | A conforming all-SAME case violates the claimed relationship. |
| H-002 | Bounded transfer finds useful unstored semantic tuples. | Open | No incremental validated tuples over exact retrieval on held-out tasks. |
| H-003 | Method-relevant trees improve discovery over generic hierarchies. | Open | No improvement at matched total cost, or worse coverage. |
| H-004 | SI and independent LLM generation contribute complementary validated candidates. | Open | No unique validated semantic contributions in the tested setting. |
| H-005 | Fusion improves useful coverage under matched resources. | Open; mixed replay illustration | Fusion matches or underperforms stronger single-plane baselines. |
| H-006 | On-demand perspectives reduce organization burden without unacceptable loss. | Open | Build, query and maintenance costs do not improve at required quality. |
| H-007 | Repeated validated residuals can yield reusable transfer operators. | Open; authored examples | Operators fail independent qualification or do not generalize. |
| H-008 | Digital-first domains permit practical method-learning closure. | Open; local fixtures only | Integrated loop cannot complete or is no better than direct reuse. |
| H-009 | Qualified operators improve future method-learning ability. | Open | Same-library operator ablation shows no held-out benefit. |
| H-010 | Domain plugins extend the kernel without domain-specific rewrites of its semantics. | Open | New domains require incompatible core semantics or fail closure. |

A null or adverse result narrows a claim; it is not a reason to delete evidence. Numerical thresholds, task populations, resource limits and statistical analysis must be frozen before comparative execution. Avoid choosing a favorable budget after observing results.

## 8. Digital-first evidence and limits

Digital computation, AI coding and finite formal reasoning provide explicit contracts, repeatable inputs and executable checks. EX-002 through EX-004 demonstrate local ingredients of closure. They do not demonstrate an autonomous system discovering methods, validating them and learning operators without authored intervention.

The strategic hypothesis in [IBMT-009](../papers/IBMT-009-Digital-First-Method-Learning-Hypothesis.md) is therefore a research prioritization claim: start where closure is tractable. It is not a claim that digital domains are always easy, that physical knowledge is irrelevant, or that success transfers automatically to embodiment.

Measure expressibility, transferability, executability, verifiability and relayability separately. A high value in one dimension cannot compensate for a missing mandatory obligation in another.

## 9. Method knowledge versus growing method intelligence

Distinguish four outcomes:

1. Reusing a known implementation on a new input.
2. Validating a previously unstored method tuple within a declared scope.
3. Qualifying a reusable transformation or decision operator.
4. Improving future method discovery or validation on unseen tasks through that operator.

Only the fourth directly supports the growth hypothesis. Compare A: original library; B: expanded library; C: the same expanded library plus qualified operators. Keep task access, generic templates, compute and validation budgets comparable. Include strong generic code reuse, case-based retrieval and direct synthesis baselines. Report semantic keys separately from implementation variants. A novel tuple relative to a snapshot is not a claim of scientific novelty.

## 10. Evidence contract and provenance

Use [SPEC-005](../specs/SPEC-005-Execution-Validation-and-Evidence-Contract.md) for formal evidence envelopes. A research evidence entry should additionally link the claim ID, task and snapshot versions, source and target method refs, candidate variant, generator exposure log, validation plan, oracle identity, actual observations, resource ledger, verdict, counterexamples and limitations.

VALIDATED is scoped to a claim, implementation and test contract. FALSIFIED requires a trusted contradiction. INCONCLUSIVE indicates insufficient or unreliable evidence. NOT_TESTED indicates no completed test. A structural FAIL is not automatically an executed falsification. A budget stop is not a proof of absence.

Preserve raw observations and immutable revisions. A correction supersedes a claim record rather than erasing its earlier evidence. Never treat multiple echoes of one source as independent support.

## 11. Threats to validity

| Threat | Mitigation |
|---|---|
| Authored fixtures encode intended results | Use independently constructed tasks and hidden tests. |
| Shared oracle assumptions | Review contracts, use alternative oracles and mutation tests. |
| Data or prompt leakage | Freeze tasks; separate generation and evaluation; log exposure. |
| Unequal resources | Report setup, generation, token, search, execution and validation costs. |
| Variant inflation | Deduplicate semantic keys; retain implementation-level outcomes. |
| Selection bias | Register all tasks, failures, timeouts and unresolved outcomes. |
| Overfitting operators | Separate discovery, qualification and held-out evaluation sets. |
| Domain mismatch | Record plugin, environment, hardware and scope revisions. |
| Related-work incompleteness | Conduct a systematic literature review before novelty claims. |

## 12. Evidence promotion and research relay

A recurring residual may motivate a candidate structure. It does not itself authorize an update. Follow [SPEC-006](../specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md): localize, probe, propose a versioned delta, validate, regress, qualify on held-out tasks, obtain approval, and publish an immutable update with rollback information.

Candidate operators in the examples and extensions are authored hypotheses. Their names and illustrative transformations are not evidence of automatic learning. A persistent perspective or new plane must justify its maintenance cost and scope; retirement must preserve historical evidence.

## 13. Validation priorities

First establish schema and kernel conformance, then a complete digital execution and evidence loop. Next run real independent SI and LLM generation under the same task contract. Only after this should operator learning and perspective growth be evaluated. Advanced operation transformations, multi-plane search and embodied experiments remain incremental extensions.

See [MVP-VALIDATION-ROADMAP](MVP-VALIDATION-ROADMAP.md), [TESTABLE-HYPOTHESES](TESTABLE-HYPOTHESES.md), [OPEN-QUESTIONS](OPEN-QUESTIONS.md), [BASELINES-AND-RELATED-WORK](BASELINES-AND-RELATED-WORK.md), [STRUCTURAL-CLAIMS-REGISTRY](STRUCTURAL-CLAIMS-REGISTRY.md) and [OPEN-RESIDUALS-AND-RELAY](OPEN-RESIDUALS-AND-RELAY.md). These companion paths are planned repository links; their availability must be checked before release.

## 14. Release statement

IBMT v0.1.0 contributes a proposed specification-first architecture, bounded executable illustrations and a falsifiable research program for imitation-based method transfer. It does not claim a complete implementation, demonstrated autonomous method learning, empirical superiority, biological equivalence or physical-world validation. The long-term vision is to make the ability to discover, generate, validate and transfer methods itself a growing intelligence object.

The most important next evidence is not another favorable toy example, but a controlled, reproducible comparison that distinguishes knowledge accumulation from improvement in method-learning ability.
