# IBMT v0.1.0 — Initial Research Release

## Imitation-Based Method Transfer (IBMT)

**From Bio-Inspired Imitation to Hierarchical Method Transfer and Growing Method Intelligence**

- **Version:** v0.1.0
- **Research project:** No. 100
- **Research initiation:** 2026-11-26
- **Authors:** Sizhe Tan & GPT-Obot (human–AI research collaboration)
- **License:** Apache-2.0
- **Release classification:** Specification-First Research Release
- **Repository:** https://github.com/sizhet/Imitation-Based-Method-Transfer

## 1. Research thesis

Intelligence does not necessarily need to begin with advanced method generation. It may begin with imitation, proceed through controlled relaxation of equivalence constraints, accumulate validated transfer experiences, and gradually transform these experiences into reusable operators for further method learning.

Method learning need not wait for a complete understanding of the physical world. Its initial breakthroughs may emerge within controllable, executable, and verifiable digital environments.

The long-term objective is not merely to accumulate more methods, but to develop structural mechanisms through which the ability to discover, generate, validate, and transfer methods can itself grow.

IBMT investigates this progression as an engineering and scientific research program, not as an established theory of biological cognition or a demonstrated general intelligence system.

## 2. What this version introduces

### Subject-SOS method representation

A method is represented by the canonical tuple `M = (S, A, O, B)`: Subject, State A, Operation, and State B. Operation is mandatory; at least one of the remaining fields must be meaningfully constrained. Partial records can support knowledge organization but are not executable transfer candidates. Unknown, unspecified, and unconstrained bindings remain distinct.

### Method clusters and hierarchical transfer

Four role-specific differential trees organize the subject, initial state, operation, and resulting state. The first kernel holds the operation contract fixed and examines SAME, SIBLING, and directional DESCENDANT relations for the other three fields. Exact imitation is the all-SAME case; nontrivial transfer requires at least one changed field. Joint compatibility, scope, and relation witnesses are required for structural admission. Missing evidence is not a negative finding.

### Heterogeneous SI–LLM intelligence

Structural Intelligence (SI) and an LLM may independently generate proposals under a common task contract. Candidate fusion preserves semantic identity, implementation variants, and provenance. Shared proposals do not constitute independent validation; LLM-only proposals do not automatically satisfy the SI hierarchy. Contextual evaluation and independent proposal generation are distinct roles.

### Evidence-governed method learning

Structural admission is followed by execution, independent validation, residual localization, and reviewed structural relay. A proposed correction becomes reusable knowledge only within its supported scope. Versioned snapshots, regression checks, explicit leftovers, and rollback protect the learning loop.

### Growing method intelligence

Recurring transfer residuals may suggest reusable CCC/MDT structures, perspectives, and transfer operators. Their qualification requires evidence beyond the episodes from which they were derived. Growth must be distinguished from simple library expansion through controlled held-out comparisons.

### Digital-first research strategy

IBMT prioritizes executable digital domains, including search, software transformations, and finite formal reasoning. Domain plugins separate representation, execution, and validation obligations. Embodied transfer remains an extension requiring grounding, physical evidence, and safety authorization.

## 3. Research assets

The planned v0.1.0 release inventory includes:

| Asset | Count | Role |
|---|---:|---|
| Core papers | 10 | Research thesis and architecture |
| Engineering specifications | 6 | Representation, organization, kernel, fusion, validation, relay |
| Bottom-up examples | 6 | Bounded demonstrations and executable fixtures |
| Research extensions | 5 | Advanced transfer, perspectives, planes, decision, embodiment |
| Research governance documents | 7 | Claims, hypotheses, baselines, questions, validation and relay |
| Architecture figures | 10 | Conceptual illustrations, subject to final artwork review |

The research registry defines 14 structural claims, 11 evidence records, 10 hypotheses, 28 open questions, and 20 open residuals. Nine proposed Relay Pieces provide independently addressable research opportunities; they are not completed implementations.

## 4. Evidence available in this research package

The examples include bounded, locally replayed fixtures rather than a benchmark of a complete IBMT runtime.

| Example | Reported bounded observation | Limitation |
|---|---|---|
| EX-001 | 36 raw cat-jumping combinations; 18 hierarchy-admitted | Artificial capability model, not biomechanics |
| EX-002 | 100 raw combinations; 4 joint-admitted; 12 valid cases passed, 3 invalid cases rejected | Authored projection; not a full tree traversal implementation |
| EX-003 | 121 stable identity-deduplication sequences | Finite fixture; no general synthesis claim |
| EX-004 | 1,152 finite Horn reasoning comparisons | Restricted finite reasoning, not general first-order logic |
| EX-005 | 54 raw symbolic grasp combinations; 17 admitted | No physical robot or physics simulation validation |
| EX-006 | 341 input sequences for synthetic candidate replay | No live independent SI–LLM experiment |

EX-002 includes an arbitrary-match binary-search mutant that returns index 2 instead of the required first matching index 1. This illustrates why structural similarity and execution correctness must remain separate.

These observations support bounded examples and specification development. They do not establish superiority over generic reuse, analogical reasoning, case-based reasoning, program synthesis, or LLM-only methods. The related-work survey is preliminary. No independent replication, integrated runtime conformance, or held-out growth qualification is claimed.

## 5. Engineering roadmap

| Gate | Objective |
|---|---|
| G0 | Structural and schema conformance |
| G1 | Deterministic pure-SI transfer enumeration |
| G2 | Reproducible digital method-learning closure |
| G3 | Controlled comparative and heterogeneous discovery |
| G4 | Reusable operator and growth qualification |
| G5 | Domain-plugin extensibility |

G2 is the first complete MVP target, not an achieved milestone. A first implementation should connect a pinned method registry, finite transfer kernel, binary-search plugin, independent oracle, evidence store, and residual/relay mechanism. A subsequent episode should demonstrably consume a reviewed update from an earlier episode.

Operation-changing transfer, autonomous tree construction, adaptive scoring, multi-plane search, and autonomous operator evolution are deliberately deferred from the initial kernel.

## 6. Start here

- [README](README.md) — research overview.
- [START-HERE](START-HERE.md) — audience-specific reading paths.
- [CONTENTS](CONTENTS.md) — complete asset map.
- [GLOSSARY](GLOSSARY.md) — terminology and semantic boundaries.
- [IBMT-005](papers/IBMT-005-Hierarchical-Method-Transfer-MVP-Algorithm.md) — core algorithm.
- [SPEC-003](specs/SPEC-003-Hierarchical-Transfer-Kernel.md) — normative kernel contract.
- [EX-002](examples/EX-002-Binary-Search-Method-Transfer-Lab.md) — recommended first digital lab.
- [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md) — evidence boundaries.
- [MVP Validation Roadmap](research/MVP-VALIDATION-ROADMAP.md) — implementation and acceptance gates.
- [Future Directions](FUTURE-DIRECTIONS.md) — long-term research agenda.

## 7. Invitation to Collective Learning

IBMT welcomes small, reproducible contributions: a counterexample, a corrected contract, a conformance fixture, an alternative baseline, a localized residual, or a qualified method-transfer operator.

The highest-priority opportunities are RP-001 (Kernel Conformance) and RP-002 (Digital Closure). Subsequent research may address heterogeneous discovery, perspective learning, multi-plane organization, and growth qualification.

See [RELAY-INVITATION](RELAY-INVITATION.md) and [Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md). Contributions should identify the target claim or residual, preserve provenance, provide reproducible evidence, state scope and cost, and leave unresolved questions explicit.

## 8. Citation and publication

Use [CITATION.cff](CITATION.cff) for repository citation metadata. The human researcher is Sizhe Tan; GPT-Obot is acknowledged as the AI research collaborator. Platform-specific creator fields should follow the applicable archive policy. The intended license is Apache-2.0.

The DOI and formal publication date will be supplied at archival release. No DOI is asserted in this draft.

## 9. Closing perspective

Start with imitation. Relax constraints deliberately. Validate every transfer. Preserve the residual. Qualify the next operator.

The research question is not only whether intelligence can learn more methods, but whether it can learn better ways of learning methods.

---

## Maintainer checklist — remove this section before publishing

This is a release-note draft, not confirmation of a published release.

- [ ] Verify the complete repository inventory and relative links, including implementation and relay README files.
- [ ] Copy and verify the standard Apache-2.0 LICENSE.
- [ ] Resolve the figure correction queue in FIGURE-INDEX.md; verify ten distinct files, canonical names, legibility, and the preferred size below 300 KB per PNG.
- [ ] Replay executable fixtures and record environment, outputs, and scope; do not claim unrun conformance tests.
- [ ] Validate CFF and Zenodo metadata against applicable schemas and confirm creator/AI attribution policy.
- [ ] Synchronize the actual release date and version across metadata and CHANGELOG; add the assigned DOI when available.
- [ ] Confirm the repository tag v0.1.0 and archive contents before publication.
