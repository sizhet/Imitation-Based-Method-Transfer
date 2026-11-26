# FIGURE INDEX — IBMT

**Imitation-Based Method Transfer (IBMT)**  
*From Bio-Inspired Imitation to Hierarchical Method Transfer and Growing Method Intelligence*  
Research Project No. 100 · v0.1.0 · Sizhe Tan & GPT-Obot

## 1. Purpose and authority

This index defines the intended semantic content, placement and release obligations of the ten architecture figures. Figures are explanatory assets, not normative specifications or independent evidence. The six [engineering specifications](CONTENTS.md) govern implementation; [CLAIMS-AND-EVIDENCE](research/CLAIMS-AND-EVIDENCE.md) governs evidence attribution. If an illustration disagrees with a specification, correct the illustration rather than changing the contract to fit it.

All ten entries are planned canonical repository paths. Generated artwork is draft material pending semantic review, filename normalization, compression and release approval. No entry is certified release-ready by this index.

## 2. Figure inventory

| ID | Canonical asset | Primary paper | Status |
|---|---|---|---|
| Fig-001 | [Grand architecture](figures/Fig-001-IBMT-Grand-Architecture.png) | [IBMT-001](papers/IBMT-001-Grand-Architecture-and-Research-Thesis.md) | Draft / review required |
| Fig-002 | [From imitation to advanced method transfer](figures/Fig-002-From-Imitation-to-Advanced-Method-Transfer.png) | [IBMT-002](papers/IBMT-002-From-Imitation-to-Method-Transfer.md) | Draft / review required |
| Fig-003 | [Subject-SOS method representation](figures/Fig-003-Subject-SOS-Method-Representation.png) | [IBMT-003](papers/IBMT-003-Subject-SOS-Method-Representation.md) | Draft / review required |
| Fig-004 | [Method clusters and four differential trees](figures/Fig-004-Method-Clusters-and-Four-Differential-Trees.png) | [IBMT-004](papers/IBMT-004-Method-Clusters-and-Hierarchical-Differential-Trees.md) | Draft / review required |
| Fig-005 | [Hierarchical method transfer MVP](figures/Fig-005-Hierarchical-Method-Transfer-MVP.png) | [IBMT-005](papers/IBMT-005-Hierarchical-Method-Transfer-MVP-Algorithm.md) | Draft / review required |
| Fig-006 | [SI–LLM dual-plane method transfer](figures/Fig-006-SI-LLM-Dual-Plane-Method-Transfer.png) | [IBMT-006](papers/IBMT-006-Heterogeneous-SI-LLM-Dual-Plane-Method-Transfer.md) | Draft / review required |
| Fig-007 | [Perspective lifecycle and growing intelligence](figures/Fig-007-Perspective-Lifecycle-and-Growing-Intelligence.png) | [IBMT-007](papers/IBMT-007-Growing-Transfer-Intelligence-CCC-and-MDT.md) | Draft / review required |
| Fig-008 | [Method-learning closure and domain plugins](figures/Fig-008-Method-Learning-Closure-and-Domain-Plugins.png) | [IBMT-008](papers/IBMT-008-Method-Learning-Closure-and-Domain-Boundaries.md) | Draft / review required |
| Fig-009 | [Digital-first method-learning roadmap](figures/Fig-009-Digital-First-Method-Learning-Roadmap.png) | [IBMT-009](papers/IBMT-009-Digital-First-Method-Learning-Hypothesis.md) | Draft / review required |
| Fig-010 | [From method transfer to intelligence evolution](figures/Fig-010-From-Method-Transfer-to-Intelligence-Evolution.png) | [IBMT-010](papers/IBMT-010-From-Method-Transfer-to-Growing-Method-Intelligence.md) | Draft / review required |

## 3. Figure descriptions and insertion guide

The insertion anchors below refer to existing numbered paper headings. Insert after the introductory paragraph of the named section, before detailed derivations or examples. The Markdown snippets are proposed insertions, not changes already applied to the papers. Do not embed an uncorrected draft in a release.

### Fig-001 — Grand architecture

- **Asset:** `figures/Fig-001-IBMT-Grand-Architecture.png`
- **Primary placement:** [IBMT-001](papers/IBMT-001-Grand-Architecture-and-Research-Thesis.md), section 4. Grand architecture.
- **Companion references:** SPEC-001, SPEC-003, SPEC-004, SPEC-005, SPEC-006.
- **Claim / hypothesis context:** C-001–C-009; H-008, H-009. These references identify the subject of the illustration, not evidence supplied by the image.
- **Intended content:** Show the native method record, fixed-operation SI kernel, optional independent LLM plane, common admission, execution, independent validation and reviewed relay. Separate the first MVP from later operator qualification.
- **Release review:** Correct the expansion of IBMT to Imitation-Based Method Transfer; align all SPEC labels with CONTENTS; use candidate rather than achieved growth language.

Suggested Markdown (after approval):

```markdown
![Fig-001: Grand architecture](../figures/Fig-001-IBMT-Grand-Architecture.png)

*Fig-001. Show the native method record, fixed-operation SI kernel, optional independent LLM plane, common admission, execution, independent validation and reviewed relay. Separate the first MVP from later operator qualification. Conceptual architecture; see the associated specifications and evidence register for validation status.*
```

### Fig-002 — From imitation to advanced method transfer

- **Asset:** `figures/Fig-002-From-Imitation-to-Advanced-Method-Transfer.png`
- **Primary placement:** [IBMT-002](papers/IBMT-002-From-Imitation-to-Method-Transfer.md), section 6. Three research levels.
- **Companion references:** SPEC-003; EXT-001; EX-001, EX-002.
- **Claim / hypothesis context:** C-003–C-006; H-001, H-002. These references identify the subject of the illustration, not evidence supplied by the image.
- **Intended content:** Show exact imitation as all-SAME, basic transfer as at least one non-SAME relation with fixed O, and advanced transfer as a deferred extension. Validation applies at every level.
- **Release review:** Do not confuse implementation phases with transfer levels. Replace any epsilon-based equality example with deterministic comparator equivalence under FindFirstEqual@1.

Suggested Markdown (after approval):

```markdown
![Fig-002: From imitation to advanced method transfer](../figures/Fig-002-From-Imitation-to-Advanced-Method-Transfer.png)

*Fig-002. Show exact imitation as all-SAME, basic transfer as at least one non-SAME relation with fixed O, and advanced transfer as a deferred extension. Validation applies at every level. Conceptual architecture; see the associated specifications and evidence register for validation status.*
```

### Fig-003 — Subject-SOS method representation

- **Asset:** `figures/Fig-003-Subject-SOS-Method-Representation.png`
- **Primary placement:** [IBMT-003](papers/IBMT-003-Subject-SOS-Method-Representation.md), section 2. Canonical Subject-SOS form.
- **Companion references:** SPEC-001; EX-001.
- **Claim / hypothesis context:** C-001, C-002; H-001. These references identify the subject of the illustration, not evidence supplied by the image.
- **Intended content:** Show M=(S,A,O,B), with S as subject and A and B as input and output states. O is mandatory; at least one of S/A/B must be constrained. Complete records require all four resolved bindings.
- **Release review:** Replace M=(S,O,C,P) and any alternative four-field schema. Constraints and procedure are not substitutes for State A and State B. Distinguish unknown, unspecified and unconstrained.

Suggested Markdown (after approval):

```markdown
![Fig-003: Subject-SOS method representation](../figures/Fig-003-Subject-SOS-Method-Representation.png)

*Fig-003. Show M=(S,A,O,B), with S as subject and A and B as input and output states. O is mandatory; at least one of S/A/B must be constrained. Complete records require all four resolved bindings. Conceptual architecture; see the associated specifications and evidence register for validation status.*
```

### Fig-004 — Method clusters and four differential trees

- **Asset:** `figures/Fig-004-Method-Clusters-and-Four-Differential-Trees.png`
- **Primary placement:** [IBMT-004](papers/IBMT-004-Method-Clusters-and-Hierarchical-Differential-Trees.md), section 8. Four field projections in practice.
- **Companion references:** SPEC-002, SPEC-003; EXT-003.
- **Claim / hypothesis context:** C-004, C-005, C-012; H-003. These references identify the subject of the illustration, not evidence supplied by the image.
- **Intended content:** Show a pinned cluster of native records and four reference projections T_S, T_A, T_O, T_B. Illustrate SAME, distinct siblings sharing an immediate parent, and target descendant of source.
- **Release review:** Replace data type/operation/constraints/procedure tree labels with Subject/State A/Operation/State B. Keep native records separate. Do not imply transitive equivalence or unrestricted Cartesian compatibility.

Suggested Markdown (after approval):

```markdown
![Fig-004: Method clusters and four differential trees](../figures/Fig-004-Method-Clusters-and-Four-Differential-Trees.png)

*Fig-004. Show a pinned cluster of native records and four reference projections T_S, T_A, T_O, T_B. Illustrate SAME, distinct siblings sharing an immediate parent, and target descendant of source. Conceptual architecture; see the associated specifications and evidence register for validation status.*
```

### Fig-005 — Hierarchical method transfer MVP

- **Asset:** `figures/Fig-005-Hierarchical-Method-Transfer-MVP.png`
- **Primary placement:** [IBMT-005](papers/IBMT-005-Hierarchical-Method-Transfer-MVP-Algorithm.md), section 9. Algorithm B: bounded candidate generation.
- **Companion references:** SPEC-003, SPEC-005; EX-002.
- **Claim / hypothesis context:** C-003–C-006, C-008; H-001–H-003, H-008. These references identify the subject of the illustration, not evidence supplied by the image.
- **Intended content:** Show pinned inputs, bounded enumeration, fixed O, three directional relations and joint gate, deduplication, diagnostics, execution and independent validation.
- **Release review:** Show PASS/FAIL/UNRESOLVED separately and truncation as incomplete coverage. Use first-match binary search, not arbitrary match or epsilon equality. Label fixture counts as bounded observations.

Suggested Markdown (after approval):

```markdown
![Fig-005: Hierarchical method transfer MVP](../figures/Fig-005-Hierarchical-Method-Transfer-MVP.png)

*Fig-005. Show pinned inputs, bounded enumeration, fixed O, three directional relations and joint gate, deduplication, diagnostics, execution and independent validation. Conceptual architecture; see the associated specifications and evidence register for validation status.*
```

### Fig-006 — SI–LLM dual-plane method transfer

- **Asset:** `figures/Fig-006-SI-LLM-Dual-Plane-Method-Transfer.png`
- **Primary placement:** [IBMT-006](papers/IBMT-006-Heterogeneous-SI-LLM-Dual-Plane-Method-Transfer.md), section 6. Architecture and coupling boundary.
- **Companion references:** SPEC-004, SPEC-005; EX-006.
- **Claim / hypothesis context:** C-007, C-008; H-004, H-005. These references identify the subject of the illustration, not evidence supplied by the image.
- **Intended content:** Show independent SI and LLM generation under a common task contract, separate contextual evaluator, shared semantic keys, retained implementation variants and independent oracle.
- **Release review:** Do not feed SI proposals to the independent LLM generator. LLM-only proposals need common admission but not SI hierarchy admission. Remove unverified superiority claims and epsilon equality.

Suggested Markdown (after approval):

```markdown
![Fig-006: SI–LLM dual-plane method transfer](../figures/Fig-006-SI-LLM-Dual-Plane-Method-Transfer.png)

*Fig-006. Show independent SI and LLM generation under a common task contract, separate contextual evaluator, shared semantic keys, retained implementation variants and independent oracle. Conceptual architecture; see the associated specifications and evidence register for validation status.*
```

### Fig-007 — Perspective lifecycle and growing intelligence

- **Asset:** `figures/Fig-007-Perspective-Lifecycle-and-Growing-Intelligence.png`
- **Primary placement:** [IBMT-007](papers/IBMT-007-Growing-Transfer-Intelligence-CCC-and-MDT.md), section 10. Perspective lifecycle and organizational restraint.
- **Companion references:** SPEC-006; EXT-002, EXT-003.
- **Claim / hypothesis context:** C-009, C-011, C-012; H-006, H-007. These references identify the subject of the illustration, not evidence supplied by the image.
- **Intended content:** Show persistent, on-demand and emerging perspectives; repeated residuals trigger candidate structures; cost, held-out reuse, qualification and approval govern promotion.
- **Release review:** Do not equate frequency or agreement with qualification. Avoid automatic promotion or guaranteed residual reduction. Keep binary-search examples within the exact comparator contract.

Suggested Markdown (after approval):

```markdown
![Fig-007: Perspective lifecycle and growing intelligence](../figures/Fig-007-Perspective-Lifecycle-and-Growing-Intelligence.png)

*Fig-007. Show persistent, on-demand and emerging perspectives; repeated residuals trigger candidate structures; cost, held-out reuse, qualification and approval govern promotion. Conceptual architecture; see the associated specifications and evidence register for validation status.*
```

### Fig-008 — Method-learning closure and domain plugins

- **Asset:** `figures/Fig-008-Method-Learning-Closure-and-Domain-Plugins.png`
- **Primary placement:** [IBMT-008](papers/IBMT-008-Method-Learning-Closure-and-Domain-Boundaries.md), section 6. Common kernel and domain plugins.
- **Companion references:** SPEC-005, SPEC-006; EX-003–EX-005; EXT-005.
- **Claim / hypothesis context:** C-006, C-009, C-014; H-008, H-010. These references identify the subject of the illustration, not evidence supplied by the image.
- **Intended content:** Show common proposal kernel and domain-specific execution, oracle, resource and safety contracts; show evidence and residual relay into a new episode.
- **Release review:** Label domain plugins as proposed unless implemented. Distinguish symbolic robotics from physical validation. Include readiness dimensions: expressibility, transferability, executability, verifiability, relayability.

Suggested Markdown (after approval):

```markdown
![Fig-008: Method-learning closure and domain plugins](../figures/Fig-008-Method-Learning-Closure-and-Domain-Plugins.png)

*Fig-008. Show common proposal kernel and domain-specific execution, oracle, resource and safety contracts; show evidence and residual relay into a new episode. Conceptual architecture; see the associated specifications and evidence register for validation status.*
```

### Fig-009 — Digital-first method-learning roadmap

- **Asset:** `figures/Fig-009-Digital-First-Method-Learning-Roadmap.png`
- **Primary placement:** [IBMT-009](papers/IBMT-009-Digital-First-Method-Learning-Hypothesis.md), section 16. A resource-conscious engineering roadmap.
- **Companion references:** research/MVP-VALIDATION-ROADMAP.md; EX-002–EX-004.
- **Claim / hypothesis context:** H-001–H-010. These references identify the subject of the illustration, not evidence supplied by the image.
- **Intended content:** Show phases 0–5 and G0–G5, with G2 as first complete MVP target; digital search, coding and finite reasoning as initial labs.
- **Release review:** Use the approved six phases and gates. Remove invented dates, releases or completed milestones. Digital-first is an investigation order, not a claim of universal transfer.

Suggested Markdown (after approval):

```markdown
![Fig-009: Digital-first method-learning roadmap](../figures/Fig-009-Digital-First-Method-Learning-Roadmap.png)

*Fig-009. Show phases 0–5 and G0–G5, with G2 as first complete MVP target; digital search, coding and finite reasoning as initial labs. Conceptual architecture; see the associated specifications and evidence register for validation status.*
```

### Fig-010 — From method transfer to intelligence evolution

- **Asset:** `figures/Fig-010-From-Method-Transfer-to-Intelligence-Evolution.png`
- **Primary placement:** [IBMT-010](papers/IBMT-010-From-Method-Transfer-to-Growing-Method-Intelligence.md), section 10. Evidence-governed growth loop.
- **Companion references:** SPEC-006; EXT-002–EXT-004; research/TESTABLE-HYPOTHESES.md.
- **Claim / hypothesis context:** C-009, C-011–C-013; H-007, H-009. These references identify the subject of the illustration, not evidence supplied by the image.
- **Intended content:** Show validated episodes, recurring residuals, candidate CCC/MDT and operators, independent qualification, versioned integration and held-out evaluation of learning ability.
- **Release review:** Separate library accumulation from operator contribution using A/B/C comparisons. Avoid guaranteed growth or autonomous discovery claims. Keep CCC and MDT terminology consistent with GLOSSARY.

Suggested Markdown (after approval):

```markdown
![Fig-010: From method transfer to intelligence evolution](../figures/Fig-010-From-Method-Transfer-to-Intelligence-Evolution.png)

*Fig-010. Show validated episodes, recurring residuals, candidate CCC/MDT and operators, independent qualification, versioned integration and held-out evaluation of learning ability. Conceptual architecture; see the associated specifications and evidence register for validation status.*
```

## 4. Secondary placement and reading routes

| Destination | Recommended figures | Purpose |
|---|---|---|
| README.md | 001, optionally 010 | Overall thesis and long-term objective |
| START-HERE.md | 005 or 008 | Bottom-up orientation |
| SPEC-001 / SPEC-002 | 003 / 004 | Representation and organization |
| SPEC-003 / SPEC-004 | 005 / 006 | Admission and independent generation |
| SPEC-005 / SPEC-006 | 008 / 010 | Validation and reviewed evolution |
| EXT-002 / EXT-003 | 007 / 004 | Perspective lifecycle and organizational projections |
| research/MVP-VALIDATION-ROADMAP.md | 009 | Implementation gates |

For a root document, use `figures/Fig-...png`; for a document one directory below root, use `../figures/Fig-...png`. Prefer one primary illustration per paper. Secondary placements are optional; avoid repeating large graphics where a link suffices. Use descriptive alt text and keep captions as selectable Markdown text.

## 5. Cross-figure semantic acceptance contract

- IBMT always expands to **Imitation-Based Method Transfer**.
- Subject-SOS is M=(S,A,O,B); the four trees are role projections, not four alternative method schemas.
- The MVP holds O fixed. SAME, SIBLING and DESCENDANT are scoped relations with witnesses, not interchangeable equivalence classes. The target is the descendant in the directional case.
- Joint compatibility is a separate gate. Admission is not validation; unresolved and budget exhaustion are not falsification.
- Independent LLM generation must not see SI proposals before generation; contextual evaluation is a distinct role. Fusion preserves provenance and variants.
- Binary-search examples use FindFirstEqual@1: return the smallest matching index or -1 under a deterministic total preorder. Reject unsupported inputs; do not introduce approximate equality or arbitrary duplicate selection.
- Validation is scoped to an implementation, task and evidence contract. A symbolic or finite fixture does not establish general correctness or physical safety.
- Perspective promotion and CCC/MDT/operator qualification require evidence and review. Use the same expanded library with and without operators to test incremental growth.
- Roadmap: G0 conformance; G1 correct enumeration; G2 reproducible closure; G3 controlled comparison; G4 operator qualification; G5 domain extensibility. G2 is the first MVP target, not an achieved milestone.

## 6. Artwork inventory and correction queue

The working session exposes eight distinct PNG paths for ten previously generated figures. Figures 002, 007 and 009 were delivered with the same generic basename, so only one current file at that path is visible. Its exact figure identity must be confirmed visually before assigning a canonical name. The other seven paths have distinct names consistent with figures 001, 003, 004, 005, 006, 008 and 010. This is a filename inventory, not a visual certification. Recover the original separate images from their conversation attachments or regenerate them if necessary. Never copy one image into three canonical filenames.

All eight currently visible PNGs exceed the project target of 300,000 bytes per figure. Preserve original drafts outside the release tree; resize and optimize only after semantic correction. Inspect the final image at normal reading size. If small labels become illegible, simplify the diagram instead of compressing it further. Prefer concise diagrams over dense posters.

Priority corrections: Fig-003 and Fig-004 (core schema), Fig-001 (project identity and specification references), Fig-005 and Fig-006 (admission and validation), Fig-009 (roadmap). All remaining figures require the same semantic review. No correction is claimed to have been applied to the PNGs by this document.

## 7. Release checklist

- [ ] Ten distinct images recovered or regenerated, visually identified and named exactly as in the inventory.
- [ ] English labels and captions checked against the normative documents.
- [ ] Figure-specific corrections in section 3 completed.
- [ ] No invented measurements, milestones, performance claims or physical validation claims.
- [ ] Each PNG is readable and below 300,000 bytes, or an explicit exception is documented.
- [ ] Primary insertion links resolve from their actual repository locations.
- [ ] Root and secondary references resolve; no draft image is presented as final evidence.
- [ ] Final image dimensions, byte sizes and checksums recorded in the release review.
- [ ] Changes documented in CHANGELOG and reviewed before tagging.

## 8. Maintenance and structural relay

A revised specification may invalidate an illustration without invalidating the underlying research thesis. Record the affected figure ID, source contract revision, discrepancy, proposed correction, reviewer and replacement asset checksum. Preserve the earlier version in repository history. Treat figure changes as documentation deltas; they do not promote a claim or qualify an operator.

Related navigation: [README](README.md) · [START-HERE](START-HERE.md) · [CONTENTS](CONTENTS.md) · [GLOSSARY](GLOSSARY.md) · [Structural Claims Registry](research/STRUCTURAL-CLAIMS-REGISTRY.md) · [Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md).

> A figure should make a structure easier to understand without making its evidence boundary harder to see.
