# IBMT — Structural Claims Registry

**Imitation-Based Method Transfer**  
**Research Project No. 100 | v0.1.0 | Research governance**  
**Authors:** Sizhe Tan & GPT-Obot  
**Research initiation:** 2026-11-26  
**Status:** Initial registry; integrated conformance and comparative qualification pending.

## 1. Purpose

A structural claim is an addressable research object, not merely a sentence in a paper. Its meaning, assumptions, dependencies, evidence, counterexamples and revision history must remain inspectable as the system evolves. This registry applies IBMT's own residual-first and versioned relay principles to its scientific governance.

The registry preserves the fourteen C-identifiers established in [Claims and Evidence](CLAIMS-AND-EVIDENCE.md). It complements the experimental protocols in [Testable Hypotheses](TESTABLE-HYPOTHESES.md), the research questions in [Open Questions](OPEN-QUESTIONS.md), and the comparison designs in [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md). It does not amend SPEC-001–006 or assert that their runtime exists.

## 2. Claim identity and evidence semantics

Use `C-xxx@revision` as a local research reference. All initial records below are revision 1. The stable ID identifies a continuing claim lineage; a revision identifies an immutable formulation and scope. A materially different proposition should receive a new ID rather than silently inheriting evidence.

Retain the existing classes DEF (definition), PROP (conditional proposition), FIX (bounded fixture observation), HYP (empirical hypothesis), and VIS (research vision). E0–E5 retain their meanings from Claims and Evidence. E1 is specification or derivation; E2 is a finite executable fixture. E3 integrated conformance, E4 controlled comparison, and E5 independent replication or qualified cross-domain evidence remain pending. Evidence levels are not confidence scores and are not automatically inherited across dependencies.

The initial registry uses `ACTIVE` for a current formulation. This is a governance state, not a truth verdict. Each record separately identifies its support and limitations. An implementation violating a normative definition is a conformance failure; it does not by itself disprove an empirical hypothesis. A counterexample to a conditional proposition must satisfy its premises.

## 3. Record contract

Each record contains a stable ID, revision, class, statement, scope, prerequisites, evidence references, limiting or disconfirming observations, hypothesis links, and next qualification step. Dependencies identify obligations that must be reviewed together; they are not proofs. Evidence references identify supporting artifacts, not interchangeable votes.

```yaml
claim_id: C-003
revision: 1
status: ACTIVE
class: PROP
statement: Exact imitation is the all-SAME special case of fixed-operation admission.
scope: complete resolved methods in a pinned organization and task context
requires: [C-001@1, C-002@1, C-004@1, C-005@1]
evidence_level: E1
normative_refs: [SPEC-003]
fixture_refs: []
hypothesis_refs: [H-001]
qualification: integrated all-SAME and gate-failure conformance cases
supersedes: null
```

This is a logical record example, not a new machine-readable normative schema. Production records must pin the actual artifact revisions and content digests when available. Missing digests are explicit release work, not invented identifiers.

## 4. Representation and identity

### C-001 — Subject-SOS representation

**Class/support:** DEF; E1. **Authority:** SPEC-001. **Dependencies:** none.

**Statement:** A method can be represented as (S,A,O,B), with operation mandatory and at least one other constrained field. Partial records are not executable methods.

**Conditions:** Each constrained field resolves to a role-correct versioned entity. Complete executable proposals require all four fields and the applicable task and operation contracts. A textual label alone is not canonical identity.

**Challenge:** A schema accepting a missing operation or an operation-only record violates the definition. A domain requiring temporal, relational or stochastic context not expressible through the bindings and explicit contracts exposes a representation adequacy residual, not a reason to hide the extra state.

**Next:** Validate schema and registry resolution; test expressive adequacy in digital and formal reasoning domains. **Hypotheses:** H-001, H-008, H-010.

### C-002 — Distinct incomplete binding semantics

**Class/support:** DEF; E1. **Authority:** SPEC-001. **Dependencies:** C-001.

**Statement:** Unknown, unspecified and unconstrained bindings are distinct. None is an automatic wildcard.

**Conditions:** Unknown means the relevant value is not established; unspecified means no value was supplied; unconstrained means the task explicitly does not restrict that field. None supplies a resolved entity witness for the complete fixed-operation kernel.

**Challenge:** A missing field matching every node, or an unknown value being converted into a known failure, is a conformance defect. Preserve the original binding mode through serialization and proposal preparation.

**Next:** Round-trip and missing-binding tests, including unresolved references and role mismatches. **Hypotheses:** H-001, H-008.

## 5. Structural transfer and compatibility

### C-003 — Imitation as a special case

**Class/support:** PROP; E1. **Authority:** SPEC-003. **Dependencies:** C-001, C-002, C-004, C-005.

**Statement:** Exact imitation is the all-SAME special case of fixed-operation admission.

**Conditions:** Complete resolved source and target, identical operation, eligible source, pinned role trees and task context, and all hard gates passing. SAME uses canonical identity within the resolved organization. Imitation is a property of a source path; one target may also have a transfer path from another source.

**Challenge:** A conforming all-SAME pair rejected despite all other gates passing contradicts the intended relationship. A pair with a failed joint constraint is not a counterexample to the conditional proposition.

**Next:** Exhaustive finite relation cases and multi-source provenance tests. **Hypothesis:** H-001.

### C-004 — Directional hierarchical candidate space

**Class/support:** DEF/FIX; E1–E2. **Authority:** SPEC-002/003. **Evidence:** EV-001, EV-005. **Dependencies:** C-001, C-002.

**Statement:** SAME, SIBLING and directional DESCENDANT relations define a bounded structural candidate space.

**Conditions:** One pinned perspective per role in the selected cluster; sibling means distinct nodes with the same immediate parent; descendant means target below source. Scope and edge assertions must be resolved. A missing mapping is unresolved, even for identical labels.

**Challenge:** Reverse ancestor traversal, sibling transitive closure, or unbounded enumeration violates the defined kernel. A useful method outside the selected trees limits discovery coverage but does not invalidate the relation itself.

**Next:** Compare exhaustive enumeration with indexed retrieval and generic hierarchies; preserve witness paths. **Hypotheses:** H-002, H-003.

### C-005 — Joint compatibility is a separate gate

**Class/support:** DEF/FIX; E1–E2. **Evidence:** EV-002, EV-005. **Authority:** SPEC-003. **Dependencies:** C-001, C-004.

**Statement:** Structural admission obligations and joint compatibility obligations are distinct; both must pass for formal SI admission.

**Conditions:** Fixed operation, resolved scope and eligible source. Joint predicates evaluate the tuple rather than independent field similarities. Known FAIL dominates UNRESOLVED; otherwise unresolved obligations prevent admission.

**Challenge:** Binary search on an incompatible ordering or a grasp requiring unavailable geometry may pass individual hierarchy checks yet fail the joint contract. An implementation admitting such a tuple despite a known hard conflict is nonconforming.

**Next:** Mutate cross-field constraints and test PASS/FAIL/UNRESOLVED precedence. Authored constraints do not demonstrate autonomous CCC learning. **Hypotheses:** H-002, H-003, H-008.

## 6. Evidence and hybrid generation

### C-006 — Independent validation

**Class/support:** DEF/FIX; E1–E2. **Authority:** SPEC-005. **Evidence:** EV-002, EV-003, EV-004. **Dependencies:** C-001, C-005.

**Statement:** Proposal generation and independent validation must remain separate.

**Conditions:** Freeze the test contract, implementation variant, oracle and environment. Independence concerns the validation logic and evidence path; shared authorship is disclosed. A successful finite test establishes only its scoped claim.

**Challenge:** An arbitrary-match binary search can violate first-match semantics; inconsistent proof bindings can invalidate a certificate. A generator grading its own unsupported answer is not independent validation.

**Next:** Alternative oracles, mutation tests, hidden cases and integrated evidence envelopes. **Hypotheses:** H-002, H-008, H-009.

### C-007 — Provenance-preserving SI–LLM fusion

**Class/support:** DEF/FIX; E1–E2. **Authority:** SPEC-004. **Evidence:** EV-006. **Dependencies:** C-001, C-006.

**Statement:** SI and LLM proposals can be fused while preserving origin and implementation variants.

**Conditions:** Shared task, fixed operation, canonical schema and resolved semantic keys. Independent generation precedes exposure to the other generator's output. LLM-only proposals may enter the hybrid queue without claiming SI hierarchy admission. Contextual evaluation is a distinct role.

**Challenge:** Collapsing distinct implementations into one verdict, losing source paths, or counting shared output as independent corroboration violates the design. EV-006 uses authored replay queues; fusion does not outperform SI in validated variant count at budget three.

**Next:** Live paired experiments with exposure logs, semantic deduplication and equal end-to-end budgets. **Hypotheses:** H-004, H-005.

### C-008 — Unknown and budget exhaustion are not negative evidence

**Class/support:** DEF/FIX; E1–E2. **Authority:** SPEC-003/005. **Evidence:** EV-005, EV-009. **Dependencies:** C-002, C-005, C-006.

**Statement:** Unresolved constraints and exhausted budgets must not be treated as negative evidence.

**Conditions:** Separate relation outcomes, run completion, validation verdicts and residual status. A truncated search cannot claim exhaustive absence. An untested variant remains NOT_TESTED; an unreliable completed test may be INCONCLUSIVE.

**Challenge:** Treating a missing echo, stale reference or timeout as a trusted contradiction is invalid. A known scoped conflict may still be recorded even if unrelated obligations are unknown.

**Next:** Budget-boundary tests, atomic candidate commits and coverage reporting. **Hypotheses:** H-002, H-005, H-008.

## 7. Structural evolution and extensions

### C-009 — Residual-driven structural relay

**Class/support:** DEF; E1. **Authority:** SPEC-006. **Dependencies:** C-006, C-008.

**Statement:** Residuals can be recorded and routed toward candidate CCC, MDT, perspective or operator updates.

**Conditions:** Preserve the originating observation, scope and version. Localization is not causal attribution. Candidate changes require explicit preconditions, regression checks, independent qualification, approval and rollback capability.

**Challenge:** Repeated co-occurrence does not establish causation; a candidate operator failing held-out tasks must not be promoted. An expanded library alone does not prove growth of method-learning ability.

**Next:** Same-library operator ablation and multi-round held-out evaluation. **Hypotheses:** H-007, H-009.

### C-010 — Operation contract transfer

**Class/support:** DEF/FIX; E1–E2. **Evidence:** EV-007. **Authority:** EXT-001 (exploratory). **Dependencies:** C-001, C-005, C-006.

**Statement:** Operation similarity may retrieve candidates but cannot replace directional contract checks.

**Conditions:** Explicit authorization to vary the operation; source and target contracts, adapters and intermediate obligations resolved. Fixed-operation MVP remains unchanged.

**Challenge:** First-match and last-match operations differ on duplicate inputs despite sharing a search family. A composition with incompatible intermediate states is not justified by individual component validity.

**Next:** Contract-refinement and composition tests with independently checked adapters. **Hypotheses:** H-007, H-010 (extension relevance only).

### C-011 — Perspective lifecycle

**Class/support:** DEF/FIX; E1–E2. **Evidence:** EV-008. **Authority:** EXT-002 (exploratory). **Dependencies:** C-008, C-009.

**Statement:** Perspective materialization can be governed by evidence, reuse and maintenance costs.

**Conditions:** Distinguish persistent, on-demand and emerging perspectives. Account for build, query, maintenance and retirement costs; require held-out utility and approval before persistence.

**Challenge:** A frequently used perspective may still be expensive or misleading. Synthetic positive utility is not evidence of measured savings.

**Next:** Compare fixed, prebuilt and on-demand organization policies under matched quality requirements. **Hypothesis:** H-006.

### C-012 — Multi-plane organization

**Class/support:** DEF/FIX; E1–E2. **Evidence:** EV-009. **Authority:** EXT-003 (exploratory). **Dependencies:** C-004, C-007, C-008.

**Statement:** Organizational planes can preserve distinct witnesses while resolving common native references.

**Conditions:** Native records retain canonical ownership; planes reference pinned records and expose scope and provenance. Retrieval does not override admission. Cross-cluster expansion requires explicit authorization.

**Challenge:** Multiple echoes of the same observation are not multiple independent evidence items. Stale references and incomplete calls remain unresolved. Manual index fixtures do not establish distributed search performance.

**Next:** Compare native enumeration, hierarchy, horizontal indexing and multi-plane retrieval at matched costs. **Hypotheses:** H-003, H-006.

### C-013 — Scoring and decision depth

**Class/support:** DEF/FIX; E1–E2. **Evidence:** EV-010. **Authority:** EXT-004 (exploratory). **Dependencies:** C-005, C-006, C-008.

**Statement:** Scoring can prioritize investigation without overriding hard admission or validation gates.

**Conditions:** Separate action utility, confidence, cost and evidence verdict. Unknown is not zero. Probabilities require calibration. Probing may resolve a shared residual but cannot substitute for independent method validation.

**Challenge:** At budget three the synthetic shared-probe policy yields six units if the probe succeeds and zero otherwise, versus five for direct validation. This is a conditional tradeoff, not demonstrated superiority.

**Next:** Compare fixed, greedy and dependency-aware policies across unseen tasks and budgets. **Hypotheses:** H-005, H-009 (supporting research direction).

### C-014 — Grounding and domain boundaries

**Class/support:** DEF/FIX; E1–E2. **Evidence:** EV-005, EV-011. **Authority:** SPEC-005; EXT-005 (exploratory). **Dependencies:** C-001, C-005, C-006, C-008.

**Statement:** Domain-specific grounding and execution authorization are separate from method transfer.

**Conditions:** Domain plugins establish observations, capability contracts, uncertainty, environment revisions and independent validation. Symbolic readiness is not physical permission. Real trials require external authorization and appropriate safety review.

**Challenge:** A successful symbolic grasp does not establish physical grasp success; stale sensor evidence cannot justify a new physical claim. The readiness fixture enumerates conditions, not real-world risk probabilities.

**Next:** Digital closure first; separately qualify simulation, hardware interfaces and authorized physical trials. **Hypotheses:** H-008, H-010.

## 8. Dependency and change impact

The representation layer (C-001/002) supports the transfer layer (C-003/004/005). Evidence governance (C-006/008) constrains hybrid generation (C-007) and structural evolution (C-009). Extensions C-010–014 consume these obligations without changing the original kernel.

For example, revising canonical identity requires reviewing relation witnesses, fusion keys, stored-tuple detection and evidence scope. Revising an oracle requires reviewing affected validation records and any operators qualified from them. A changed score weight alone does not alter a hard contract or historical validation verdict.

Review transitive dependencies when a record changes, but do not automatically mark all dependent claims false. Record whether each dependency is unaffected, requires revalidation, or has an actual contradiction.

## 9. Claim lifecycle and counterexample handling

Proposed governance states: DRAFT, ACTIVE, UNDER_REVIEW, SUPERSEDED, WITHDRAWN. Keep evidence verdicts separate. A revision may narrow scope without rejecting all prior observations. Withdrawal retains the historical record and its reason.

A counterexample report should include claim revision, exact premise checks, task and snapshot references, implementation variant, expected and observed behavior, oracle, resource status, reproducible artifact and proposed residual localization. Classify it as a contract violation, genuine proposition counterexample, empirical adverse result, or inconclusive observation. Preserve disagreements and avoid silently rewriting the original statement to fit the result.

Use SPEC-006 residual lifecycle for investigation. A resolved residual does not automatically qualify a structural change. Promotion requires the relevant evidence contract, regression review and held-out tests where a generalization claim is made.

## 10. Growth claims and evidence firewall

H-007 and H-009 remain open. C-009 defines a route for recording and qualifying candidate operators; it does not establish that the route improves discovery. Compare original library A, expanded library B, and identical expanded library plus qualified operators C. B−A measures the effect of library expansion under the experimental controls; C−B measures the incremental effect of the operator intervention. Neither contrast alone proves indefinite growth.

Keep semantic yield separate from variant yield. Include generic reuse, case adaptation and learned-library synthesis baselines. Freeze development, qualification and held-out task families. Count operator construction and maintenance costs. Report null and adverse results, not just successful examples.

## 11. Registry maintenance and release checklist

- Preserve C-001–C-014 identity and cross-reference EV and H identifiers.
- Pin source revisions and record evidence scope, oracle and limitations.
- Check dependency references and cycles; review impacted records after changes.
- Retain counterexamples, incomplete searches and negative results.
- Never promote E2 fixtures to E3–E5 evidence without new qualifying work.
- Distinguish proposed extensions from normative fixed-operation MVP contracts.
- Record author/reviewer, revision rationale and superseded references in release history.
- Verify repository-relative links and artifact digests against the release snapshot.

The registry is initially maintained by human and AI collaboration. Automated registry validation and immutable evidence storage are future engineering tasks, not current capabilities.

## 12. Relay invitation

Contributors may select a claim, reproduce its bounded evidence, challenge its assumptions, propose a narrower formulation, or design a stronger comparative experiment. A useful relay can be a counterexample or a simpler existing method, not only an architectural extension.

Prioritize C-001–008 for the integrated MVP; C-009 for the subsequent operator-learning experiment; and C-010–014 as separately scoped extensions. See the planned [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md) and [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md).

> Make every structural claim addressable, every evidence boundary explicit, and every revision traceable. A growing intelligence architecture must also be able to revise its own scientific claims.
