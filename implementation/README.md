# IBMT Implementation

**Imitation-Based Method Transfer — v0.1.0**  
**Research Project No. 100 | Specification-First Research Program**

## 1. Purpose and implementation status

This directory is the engineering entry point for translating IBMT's research architecture into a reproducible method-learning system. It is intentionally initialized with this README rather than a speculative runtime skeleton. The modules, interfaces and commands proposed below are implementation targets, not claims of existing software.

The first MVP shall establish a small, inspectable digital learning loop. It shall not depend on autonomous method generation, a comprehensive world model, a live LLM service, or physical-world execution.

Read [START-HERE](../START-HERE.md) and the [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md) before implementing. The specifications govern normative behavior; this README is an engineering guide and does not override them.

## 2. Engineering principles

- **Specification first:** resolve identity, contract and evidence semantics before optimizing computation.
- **Conformance before runtime:** establish executable positive, negative and unresolved fixtures before integrating modules.
- **Bottom-up development:** begin with one bounded digital domain and an independent oracle.
- **Explicit leftover:** preserve unresolved constraints, exhausted budgets and unexplained failures rather than silently dropping them.
- **Evidence before promotion:** a structurally admitted candidate is not a validated method; a validated method is not automatically a qualified learning operator.
- **Versioned evolution:** preserve immutable input snapshots, provenance, regression evidence and rollback references.

## 3. Normative reading order

| Specification | Implementation responsibility |
|---|---|
| [SPEC-001](../specs/SPEC-001-Subject-SOS-Method-Schema.md) | Method identity, role bindings, completeness and registry resolution |
| [SPEC-002](../specs/SPEC-002-Method-Cluster-and-Differential-Tree-Schema.md) | Cluster snapshots, four role trees and directional witnesses |
| [SPEC-003](../specs/SPEC-003-Hierarchical-Transfer-Kernel.md) | Fixed-operation admission, bounded enumeration and diagnostics |
| [SPEC-005](../specs/SPEC-005-Execution-Validation-and-Evidence-Contract.md) | Execution plans, independent oracles and evidence envelopes |
| [SPEC-006](../specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md) | Residual localization, reviewed updates and rollback |
| [SPEC-004](../specs/SPEC-004-SI-LLM-Dual-Plane-and-Candidate-Fusion.md) | Independent proposal planes and fusion, after the first MVP |

## 4. MVP scope and gates

| Gate | Required outcome | Status |
|---|---|---|
| G0 | Schema, identity, relation and evidence conformance | Planned |
| G1 | Deterministic pure-SI candidate enumeration with witnesses and diagnostics | Planned |
| G2 | Reproducible two-episode digital method-learning closure | Planned; first MVP endpoint |
| G3 | Controlled comparative and heterogeneous discovery experiments | Deferred |
| G4 | Qualification of reusable learning operators and held-out growth tests | Deferred |
| G5 | Frozen-core domain-plugin extensibility | Deferred |

Gate completion requires recorded evidence, not merely the existence of source files. The roadmap defines the authoritative acceptance criteria.

## 5. Proposed local implementation layout

The following is a suggested Python reference implementation layout. Only this README is established by the current implementation-directory initialization. Names and packaging may change through reviewed engineering decisions.

```text
implementation/
  README.md
  pyproject.toml                 # planned
  src/ibmt/
    registry.py                 # canonical references and snapshots
    schema.py                   # input validation and completeness
    organization.py             # clusters, trees, relation witnesses
    kernel.py                   # reference enumeration and admission
    constraints.py              # scope and joint compatibility
    execution.py                # bounded plugin execution
    evidence.py                 # validation envelopes and provenance
    residual.py                 # failure localization and open residuals
    relay.py                    # reviewed versioned updates and rollback
    plugins/
      binary_search.py          # first digital domain
  fixtures/
    conformance/
    binary_search/
    relay_episodes/
  tests/
    unit/
    conformance/
    integration/
    regression/
  runs/                         # generated run manifests and evidence
```

Prefer a small local deterministic implementation, JSON-compatible records, and explicit dependency injection for plugins and oracles. Python is a proposed reference language, not a normative requirement. Do not introduce distributed infrastructure until a measured need exists.

## 6. Canonical method and organization model

A method is represented by the ordered Subject-SOS tuple `M = (S, A, O, B)` within a domain. Operation is mandatory and at least one of S, A or B must be constrained. A partial record may be useful knowledge but cannot be executed as a complete method. Unknown, unspecified and unconstrained bindings remain distinct and are never implicit wildcards.

Use pinned canonical references with revisions. Preserve four separate role projections: Subject, State A, Operation and State B. A missing tree mapping remains unresolved even when two canonical references match. A tree relation is a scoped structural witness, not a universal equivalence assertion.

## 7. Reference transfer kernel

For a complete eligible source and a complete target, require the same canonical operation contract as the task and cluster. Check target domains, scope, joint compatibility and the three role relations for S, A and B. Each relation must be SAME, SIBLING (distinct immediate siblings), or DESCENDANT (directional source-to-target). All SAME denotes imitation; at least one permitted change denotes transfer relative to that source.

The following is explanatory pseudocode, not a replacement for SPEC-003:

```text
validate request and pin snapshots
for eligible source in canonical order:
    for target in ordered finite S × A × B domains:
        meter work according to ref-v1
        evaluate operation, domain, scope, joint and relation checks
        if any check FAILS:
            record bounded rejection diagnostic
        else if any check is UNRESOLVED:
            record bounded unresolved diagnostic
        else:
            construct semantic candidate key
            atomically retain candidate and source-path witness
        honor work, candidate and diagnostic budgets
return candidates, diagnostics, counters, coverage and stop reason
```

Follow SPEC-003 for exact metering, atomic commits, ordering, key construction and termination. Preserve all admitted source paths when deduplicating semantic candidates. Distinguish stored and unstored tuples. COMPLETE, TRUNCATED and CONFIGURATION_ERROR must not be conflated with execution failure. A truncated search is not proof of nonexistence.

Implement the finite Cartesian reference algorithm first. Any later indexed or pruned implementation must preserve exhaustive admitted sets and required diagnostic semantics under the specified comparison conditions.

## 8. First domain plugin: binary search

Use [EX-002](../examples/EX-002-Binary-Search-Method-Transfer-Lab.md) as the first bounded implementation target. The fixed operation `FindFirstEqual@1` returns the smallest matching index under the declared comparator, or -1 when no match exists. Inputs are finite, sorted ascending and random-access under a deterministic total preorder. Duplicates are permitted.

The initial profiles are integer, finite float, string and integer UTC epoch-second timestamps. Enforce profile-specific type and comparator contracts. Reject unsorted input, NaN and unsupported mixed types. Do not silently substitute approximate floating-point equality or arbitrary-match binary search.

The plugin should provide preflight checks, a bounded lower-bound implementation, an independently implemented linear-scan oracle and reproducible fixtures. Preflight cost must be reported separately from search cost: an O(log n) search does not make the complete checked execution O(log n).

EX-002 reports a bounded authored projection of 100 raw combinations, 100 structural passes and four joint-admitted combinations; 12 valid cases passed and three invalid cases were rejected. These are fixture observations, not integrated runtime conformance. The new implementation must actually traverse the pinned trees and independently reproduce the expected results.

## 9. Execution and evidence boundary

Freeze the task, implementation identity, comparator, fixtures, oracle, resource limits and acceptance rules before validation. The plugin may propose or execute a method, but the oracle must not simply reuse the implementation under test.

Record VALIDATED, FALSIFIED, INCONCLUSIVE or NOT_TESTED according to SPEC-005. Evidence is scoped to the tested implementation and conditions. Preserve invalid-input outcomes separately from incorrect outputs. Record resource exhaustion and oracle disagreement explicitly. Run generated code only within an appropriately isolated, bounded environment; do not grant it network, credential or unrestricted filesystem access by default.

## 10. Two-episode method-learning closure

The first complete MVP must demonstrate more than a successful single execution.

| Step | Required demonstration |
|---|---|
| R1 | Generate and execute a candidate against a frozen task and independent oracle. |
| Counterexample | Falsify an arbitrary-match mutant on `[1, 2, 2, 2, 4]` with query `2`: expected index 1, mutant returns 2. |
| Localization | Identify the violated first-match contract; distinguish observed localization from proven causal attribution. |
| Structural delta | Propose a reviewed correction to the implementation or reusable method knowledge, with explicit scope. |
| Regression | Recheck prior cases, the counterexample and relevant boundary conditions. |
| Relay | Publish a new immutable snapshot with evidence, provenance, approval and rollback reference. |
| R2 | Execute a subsequent task that demonstrably consumes the revised snapshot and record its outcome. |

Human review is allowed and must be disclosed. A manually approved update demonstrates an assisted learning loop, not autonomous learning. A reusable operator remains a candidate until separately qualified on held-out tasks.

## 11. Conformance and acceptance checklist

- [ ] Schema fixtures cover complete and partial records, invalid roles and unresolved references.
- [ ] Tree fixtures cover SAME, immediate SIBLING, directional DESCENDANT, missing mapping and scope conflicts.
- [ ] Joint constraints preserve PASS, FAIL and UNRESOLVED, with FAIL dominating unresolved checks.
- [ ] Fixed-operation mismatch is rejected; empty target domains produce no candidates.
- [ ] Reference enumeration is deterministic; deduplication retains source witnesses.
- [ ] Budget boundaries and atomic commits produce reproducible truncation and coverage records.
- [ ] Binary-search plugin reproduces valid, invalid and mutant fixtures with an independent oracle.
- [ ] Evidence envelopes pin inputs, versions, resources and validation status.
- [ ] Residual records distinguish observation, localization and causal attribution.
- [ ] Reviewed structural updates are versioned, regression-tested and reversible.
- [ ] A second episode consumes the updated knowledge snapshot.
- [ ] A clean local run reproduces the recorded outcomes without undocumented dependencies.

These are summary checks; the individual specification test inventories and roadmap acceptance checklist remain authoritative. No box is marked complete by this README.

## 12. Work packages and deliverables

| Package | Deliverable | Dependency |
|---|---|---|
| WP0 | Machine-readable schemas and conformance fixtures | SPEC-001–003, 005–006 |
| WP1 | Registry, organization and deterministic reference kernel | WP0 |
| WP2 | Binary-search plugin and independent oracle | WP0–1 |
| WP3 | Residual records, reviewed relay and two-episode closure | WP1–2 |
| WP4 | Controlled pilot and independent SI/LLM proposal comparison | G2 |
| WP5 | Operator qualification and domain-plugin studies | Relevant G3/G4 evidence |

The first engineering milestone is WP0, not a full platform. Each package should be small enough for an independent research relay.

## 13. Run and reproducibility contract

Each future run should record a run ID, code revision, specification versions, task and snapshot references, fixture and oracle identities, resource budgets, environment/dependency versions, deterministic seed where relevant, outputs, diagnostics, evidence references and explicit leftover. Store generated outputs separately from immutable fixtures. Avoid committing credentials or private data.

Installation and test commands will be documented only when the corresponding package and test runner exist. No runnable CLI, dependency lockfile or passing integrated test suite is asserted here.

## 14. Beyond the first MVP

After G2, implement independent SI and LLM proposal planes under SPEC-004. Freeze the shared task and operation; prevent prior SI exposure to the independent LLM generator; preserve candidate variants and provenance; use a separate validation role. Compare under matched resource budgets rather than assuming fusion superiority.

For operator growth, compare A (original library), B (expanded library) and C (same expanded library plus qualified operators) on held-out tasks. C versus B is the primary growth contrast. Generic reuse and additional stored methods must not be misreported as improved learning ability.

Further directions include perspective lifecycle, multi-plane search, operation transformation, scoring and embodied grounding. See [FUTURE-DIRECTIONS](../FUTURE-DIRECTIONS.md). None is a prerequisite for G2.

## 15. Engineering relay

Begin with a specific open residual in [OPEN-RESIDUALS-AND-RELAY](../research/OPEN-RESIDUALS-AND-RELAY.md). RP-001 (kernel conformance) and RP-002 (digital closure) are proposed first contributions. Submit a minimal reproducible fixture, affected specification references, observed result, proposed delta, regression evidence and remaining uncertainty. See [RELAY-INVITATION](../RELAY-INVITATION.md).

> Build the smallest trustworthy learning loop first. Let observed residuals determine which intelligence structures need to grow next.
