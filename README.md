# IBMT — Imitation-Based Method Transfer

## From Bio-Inspired Imitation to Hierarchical Method Transfer and Growing Method Intelligence

**Research Project No. 100 · v0.1.0 (pre-release)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Initiated:** 2026-11-26  
**Planned license:** Apache-2.0  
**Status:** Specification-first research program; integrated runtime and controlled evaluation pending.  
**Repository:** [Imitation-Based-Method-Transfer](https://github.com/sizhet/Imitation-Based-Method-Transfer) (planned repository location). DOI pending.

[Start here](START-HERE.md) · [Contents](CONTENTS.md) · [Glossary](GLOSSARY.md) · [MVP roadmap](research/MVP-VALIDATION-ROADMAP.md) · [Relay invitation](RELAY-INVITATION.md)

## 1. Research thesis

Intelligence does not necessarily need to begin with advanced method generation. It may begin with imitation, proceed through controlled relaxation of equivalence constraints, accumulate validated transfer experiences, and gradually transform these experiences into reusable operators for further method learning.

Method learning need not wait for a complete understanding of the physical world. Its initial breakthroughs may emerge within controllable, executable, and verifiable digital environments.

The long-term objective is not merely to accumulate more methods, but to develop structural mechanisms through which the ability to discover, generate, validate, and transfer methods can itself grow.

IBMT is a research program for testing this thesis, not a claim that general method intelligence has already been achieved. Bio-inspired imitation motivates the design; it does not establish a biological mechanism or an empirical account of animal cognition.

## 2. Why imitation matters

Imitation provides a constrained starting point for method learning. A known method can be reproduced under the same relevant conditions. Relaxing selected identity constraints creates a directional space of possible transfers. Increasing the freedom of transformation introduces additional obligations: compatibility, execution, independent validation and, eventually, operation transformation and composition.

IBMT distinguishes three research regimes:

1. **Exact imitation:** all relevant canonical bindings remain the same within a pinned task and organization.
2. **Basic hierarchical transfer:** selected bindings change through admitted directional relations while the operation contract remains fixed.
3. **Advanced transfer:** operation transformation, composition, learned perspectives and qualified transfer operators; these are extensions, not prerequisites for the first MVP.

The first regime is a special case of the second regime's admission rule. Neither identity nor hierarchical similarity alone guarantees execution success.

## 3. Subject-SOS: a minimal method representation

```text
Subject: StateA -- Operation --> StateB
M = (S, A, O, B)
```

| Field | Role |
|---|---|
| S | Subject or acting computational entity |
| A | Initial state or input-state binding |
| O | Operation, with a versioned semantic contract |
| B | Resulting state or output-state binding |

The operation is mandatory. At least one of the other three fields must be constrained in a partial method record. A complete method has all four fields constrained and resolved. Unknown, unspecified and unconstrained are distinct modes; none silently becomes a wildcard. Constraints, implementation variants, evidence and provenance are associated records, not replacements for the four fields.

The canonical semantic key includes the domain and ordered versioned bindings; candidate identity also includes the pinned task context as specified in SPEC-003. Implementation variants remain separately traceable.

See [SPEC-001](specs/SPEC-001-Subject-SOS-Method-Schema.md).

## 4. Method clusters and four differential trees

A method cluster organizes related method records around a historical method or abstract template, within a declared perspective and scope. Its four role-specific differential trees are:

| Tree | Organization dimension |
|---|---|
| T_S | Subject |
| T_A | Initial state |
| T_O | Operation |
| T_B | Resulting state |

The trees are organizational indexes over versioned native records. They do not replace those records or assert universal semantic equivalence. Different perspectives may produce different organizations of the same entities. In the MVP, trees are manually curated, scoped and immutable within a snapshot.

For a source binding x and target binding y, the admitted directional relation is SAME, SIBLING (distinct nodes with the same immediate parent), or DESCENDANT (target below source). The relation is evaluated with resolved mappings and scoped witnesses. Missing mappings or uncertain applicability remain unresolved; they are not negative evidence.

## 5. The fixed-operation transfer kernel

Given source M1 = (S1, A1, O1, B1) and candidate M2 = (S2, A2, O2, B2), the basic admission condition is:

```text
O1 = O2 = task.operation = cluster.operation
AND R(T_S, S1, S2)
AND R(T_A, A1, A2)
AND R(T_B, B1, B2)
AND JointCompatibility(M2, task_context)
```

All required checks must PASS. A known FAIL blocks admission; otherwise an unresolved obligation remains UNRESOLVED. All three relations SAME yields an imitation path; at least one admitted change yields a nontrivial transfer path. Multiple source paths may support the same candidate and must remain traceable.

A formal transfer proposal is not a validated method. The reference kernel uses finite bounded enumeration with deterministic ordering, explicit truncation and diagnostic accounting. Optimization must preserve the declared semantics and must not silently discard unresolved obligations.

See [SPEC-002](specs/SPEC-002-Method-Cluster-and-Differential-Tree-Schema.md) and [SPEC-003](specs/SPEC-003-Hierarchical-Transfer-Kernel.md).

## 6. The method-learning loop

```mermaid
flowchart TD
  A[Task and pinned method library] --> B[Hierarchical candidate generation]
  B --> C[Joint-constraint admission]
  C -->|PASS| D[Domain execution]
  C -->|FAIL or UNRESOLVED| F[Residual and diagnostic localization]
  D --> E[Independent validation]
  E --> F
  F --> G[Reviewed versioned relay]
  G --> A
```

Validation is scoped to the task, implementation, contract, oracle and evidence. Verdicts are VALIDATED, FALSIFIED, INCONCLUSIVE and NOT_TESTED. Resource exhaustion is not falsification. Promotion requires the evidence and review obligations in SPEC-005 and SPEC-006. A new snapshot must preserve history, regression evidence and rollback references.

The first credible learning closure requires at least two episodes: the second must actually consume knowledge or evidence from the first. Human-assisted revision is acceptable and must be disclosed. It does not demonstrate autonomous learning.

## 7. Heterogeneous SI–LLM dual-plane intelligence

The SI plane provides explicit structural organization and constrained candidate generation. An independent LLM plane may propose methods from contextual knowledge and implicit method competence. Both receive the same task and fixed operation, without exposing SI proposals to the independent LLM generator before its output is recorded.

A separate LLM evaluator may examine contextual compatibility after generation. Its judgments are evidence hints, not independent execution oracles.

Fusion preserves SI-only, shared and LLM-only provenance, semantic keys and distinct implementation variants. LLM-only proposals may enter the hybrid queue through the shared task and contract gate without pretending to possess SI hierarchy witnesses. Agreement is not proof; disagreement is not falsification.

Comparisons must include exact imitation, pure SI, independent LLM, SI plus contextual evaluation, independent fusion and bounded unconstrained substitution. Equal validation budgets and equal end-to-end budgets answer different questions. Complementarity and efficiency are empirical hypotheses.

See [SPEC-004](specs/SPEC-004-SI-LLM-Dual-Plane-and-Candidate-Fusion.md).

## 8. From transfer episodes to growing intelligence

A validated episode may reveal a reusable relation, recurring compatibility obligation or useful transformation. Repeated residuals can motivate candidate CCC and MDT structures, new perspectives and transfer operators. Such structures must be separately qualified before they are promoted for reuse.

Persistent perspectives provide recurring indexes; on-demand perspectives address current tasks; emerging perspectives are candidates for persistence when repeated evidence and held-out reuse justify their cost. More organization is not automatically better organization.

The decisive growth comparison uses three conditions:

- Original method library.
- Expanded method library without newly learned operators.
- The same expanded library with qualified operators.

The third versus second condition isolates the incremental contribution of operators on held-out task families under matched resources. Library growth alone is not evidence of growing method-learning ability.

## 9. Digital-first, not digital-only

A controllable digital environment can offer explicit states, executable operations, independent oracles and reproducible evidence. This makes digital computation, AI coding and finite formal reasoning suitable initial research domains. A domain plugin supplies task semantics, implementation adapters, execution, oracle and evidence interfaces without silently changing the core transfer semantics.

Closure readiness depends on expressibility, transferability, executability, verifiability and relayability. Symbolic or simulated robotics experiments do not establish physical success. Embodied extension requires separate grounding, sensing, safety and authorization contracts.

The digital-first hypothesis is a resource-conscious research strategy, not a claim that physical intelligence is unnecessary or that cross-domain generalization follows automatically.

## 10. First MVP and research roadmap

| Phase | Gate | Objective |
|---|---|---|
| 0 | G0 | Structural conformance |
| 1 | G1 | Pure SI bounded transfer |
| 2 | G2 | Reproducible digital learning closure |
| 3 | G3 | Controlled SI–LLM comparison |
| 4 | G4 | Perspective and operator qualification |
| 5 | G5 | Domain extensibility |

The first MVP ends at G2. Begin with EX-002, fixed `FindFirstEqual@1`, and integer, finite float, string and timestamp profiles. The operation returns the smallest matching index or -1 under its declared comparator. A linear first-match oracle detects an arbitrary-match mutant on duplicate elements. Do not introduce approximate equality as an unnoticed change of contract.

The existing fixture reports 100 raw combinations, 100 structural passes by construction and four joint-admitted combinations (one imitation and three nontrivial transfers). It is not an integrated kernel run. Reproduce these results through actual registry resolution, tree traversal and joint constraints; compare with generic parameterized reuse. The fixture demonstrates bounded behavior, not superiority.

See [MVP validation roadmap](research/MVP-VALIDATION-ROADMAP.md) and [implementation plan](implementation/README.md).

## 11. Repository reading map

The following is the intended v0.1.0 repository layout. Links to planned support files become usable when those files are installed in their designated directories.

### Core papers

- [IBMT 001 Grand Architecture and Research Thesis](papers/IBMT-001-Grand-Architecture-and-Research-Thesis.md)
- [IBMT 002 From Imitation to Method Transfer](papers/IBMT-002-From-Imitation-to-Method-Transfer.md)
- [IBMT 003 Subject SOS Method Representation](papers/IBMT-003-Subject-SOS-Method-Representation.md)
- [IBMT 004 Method Clusters and Hierarchical Differential Trees](papers/IBMT-004-Method-Clusters-and-Hierarchical-Differential-Trees.md)
- [IBMT 005 Hierarchical Method Transfer MVP Algorithm](papers/IBMT-005-Hierarchical-Method-Transfer-MVP-Algorithm.md)
- [IBMT 006 Heterogeneous SI LLM Dual Plane Method Transfer](papers/IBMT-006-Heterogeneous-SI-LLM-Dual-Plane-Method-Transfer.md)
- [IBMT 007 Growing Transfer Intelligence CCC and MDT](papers/IBMT-007-Growing-Transfer-Intelligence-CCC-and-MDT.md)
- [IBMT 008 Method Learning Closure and Domain Boundaries](papers/IBMT-008-Method-Learning-Closure-and-Domain-Boundaries.md)
- [IBMT 009 Digital First Method Learning Hypothesis](papers/IBMT-009-Digital-First-Method-Learning-Hypothesis.md)
- [IBMT 010 From Method Transfer to Growing Method Intelligence](papers/IBMT-010-From-Method-Transfer-to-Growing-Method-Intelligence.md)

### Engineering specifications

- [SPEC 001 Subject SOS Method Schema](specs/SPEC-001-Subject-SOS-Method-Schema.md)
- [SPEC 002 Method Cluster and Differential Tree Schema](specs/SPEC-002-Method-Cluster-and-Differential-Tree-Schema.md)
- [SPEC 003 Hierarchical Transfer Kernel](specs/SPEC-003-Hierarchical-Transfer-Kernel.md)
- [SPEC 004 SI LLM Dual Plane and Candidate Fusion](specs/SPEC-004-SI-LLM-Dual-Plane-and-Candidate-Fusion.md)
- [SPEC 005 Execution Validation and Evidence Contract](specs/SPEC-005-Execution-Validation-and-Evidence-Contract.md)
- [SPEC 006 Transfer Residual and Structural Relay](specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md)

### Bottom-up examples

- [EX 001 Bio Inspired Cat Jumping Transfer](examples/EX-001-Bio-Inspired-Cat-Jumping-Transfer.md)
- [EX 002 Binary Search Method Transfer Lab](examples/EX-002-Binary-Search-Method-Transfer-Lab.md)
- [EX 003 AI Coding and Executable Method Learning Lab](examples/EX-003-AI-Coding-and-Executable-Method-Learning-Lab.md)
- [EX 004 Formal Reasoning and Proof Method Transfer Lab](examples/EX-004-Formal-Reasoning-and-Proof-Method-Transfer-Lab.md)
- [EX 005 Robotic Grasping and Action Transfer](examples/EX-005-Robotic-Grasping-and-Action-Transfer.md)
- [EX 006 SI LLM Dual Plane Comparative Lab](examples/EX-006-SI-LLM-Dual-Plane-Comparative-Lab.md)

### Extensions

- [EXT 001 Beyond Fixed Operation Transfer](extensions/EXT-001-Beyond-Fixed-Operation-Transfer.md)
- [EXT 002 Perspective Lifecycle and On Demand LLM](extensions/EXT-002-Perspective-Lifecycle-and-On-Demand-LLM.md)
- [EXT 003 Multi Plane Organizational Method Transfer](extensions/EXT-003-Multi-Plane-Organizational-Method-Transfer.md)
- [EXT 004 Method Transfer Scoring and Decision Depth](extensions/EXT-004-Method-Transfer-Scoring-and-Decision-Depth.md)
- [EXT 005 From Digital Method Learning to Embodied Intelligence](extensions/EXT-005-From-Digital-Method-Learning-to-Embodied-Intelligence.md)

### Research governance

- [CLAIMS-AND-EVIDENCE](research/CLAIMS-AND-EVIDENCE.md)
- [TESTABLE-HYPOTHESES](research/TESTABLE-HYPOTHESES.md)
- [OPEN-QUESTIONS](research/OPEN-QUESTIONS.md)
- [BASELINES-AND-RELATED-WORK](research/BASELINES-AND-RELATED-WORK.md)
- [STRUCTURAL-CLAIMS-REGISTRY](research/STRUCTURAL-CLAIMS-REGISTRY.md)
- [MVP-VALIDATION-ROADMAP](research/MVP-VALIDATION-ROADMAP.md)
- [OPEN-RESIDUALS-AND-RELAY](research/OPEN-RESIDUALS-AND-RELAY.md)

### Architecture figures

See [FIGURE-INDEX](FIGURE-INDEX.md) for intended placement and captions. The ten planned figures cover the grand architecture, imitation progression, Subject-SOS, four trees, MVP, dual planes, perspective lifecycle, plugins, digital-first roadmap and intelligence evolution. Figures are explanatory drafts; normative specifications take precedence. Before release, reconcile figure labels, formulas, operation examples and roadmap stages with the specifications, and check image size and legibility.

## 12. Evidence and scientific boundaries

The repository contains ten papers, six specifications, six example labs, five extensions and seven research documents. Example and extension fixtures provide bounded observations; they do not establish integrated runtime conformance, live hybrid superiority, autonomous operator learning or physical validation. The research registry distinguishes definitions, derived propositions, fixture observations, empirical hypotheses and long-term vision.

Evidence levels range from E0 rationale to E5 independent replication or qualified cross-domain evidence. Consult the individual claim records rather than treating the repository as having a single evidence level. The current work includes E1 specifications and E2 bounded fixtures; higher-level qualification remains pending.

Related research includes analogical and derivational reasoning, case-based reasoning, imitation learning, transfer and meta-learning, program synthesis, hierarchical planning and LLM-assisted reasoning. IBMT's potential contribution is the integration and evolution of explicit transfer structures under evidence contracts. Novelty and comparative advantage remain open questions. The related-work document is a starting bibliography, not a systematic review.

## 13. Position within the SI research program

IBMT continues the research on Method Evolution and Transfer (MET), Dynamic-Growing Method Learning and Iterative Falsification/Localization (DGML-IFL), Subject-SOS, contextual equivalence (CEVI), constrained delta evolution (CDE), Mountain-Echo Search and multi-plane organization. It narrows these broader directions into a fixed-operation, bottom-up transfer kernel that can be tested before advanced organization and evolution are introduced.

Research Project No. 100 is a milestone in the authors' research sequence, not an external certification or a count of independently validated systems.

## 14. Collective learning and contribution

The [open residuals and relay registry](research/OPEN-RESIDUALS-AND-RELAY.md) proposes nine modular relay directions. Start with kernel conformance and digital closure. Contributions may include negative results, counterexamples, stronger baselines, corrected contracts, executable fixtures, domain plugins or candidate operators.

A relay package should state its source snapshot, residual ID, proposed delta, scope, dependencies, validation plan, evidence, failures, resource costs and integration conditions. Preserve unsuccessful approaches and unresolved obligations. Review and regression precede integration. See [relay directory](relay/README.md) and [future directions](FUTURE-DIRECTIONS.md).

## 15. Citation, license and release status

Suggested citation (pre-release): Sizhe Tan & GPT-Obot. *IBMT — Imitation-Based Method Transfer: From Bio-Inspired Imitation to Hierarchical Method Transfer and Growing Method Intelligence*. Research Project No. 100, v0.1.0, initiated 2026-11-26.

See [CITATION.cff](CITATION.cff), [Zenodo metadata](.zenodo.json), [CHANGELOG](CHANGELOG.md) and [release notes](GitHub-Release-Notes-v0.1.0.md). Release date and DOI must be filled only after confirmation. The intended license is [Apache-2.0](LICENSE); verify that the license file is present before publication.

---

## 📚 DBM-SI Series Navigation

See:\
[./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md](./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md)

---

**Start with imitation. Relax constraints deliberately. Validate every transfer. Preserve the residual. Qualify the next operator.**
