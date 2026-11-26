# EXT-003 — Multi-Plane Organizational Method Transfer

**IBMT — Imitation-Based Method Transfer**  
**Research Project No. 100 | v0.1.0 | Exploratory Extension**  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0

## Abstract

A method may be difficult to discover in the organization in which it is normally executed, yet easy to locate through another organization of the same knowledge. This extension connects IBMT with Mountain-Echo Search (MES), Multi-Plane Organizational Intelligence, and evidence-driven perspective evolution. It proposes a native method plane and independently maintained organizational planes connected by versioned references, directional relation witnesses, task contracts, and evidence. Cross-plane discovery expands the proposal space without silently expanding the admissible execution space. A small executable replay demonstrates complementary retrieval, joint-constraint rejection, provenance preservation, and bounded scheduling. The experiment is synthetic; it does not establish autonomous plane discovery or empirical superiority.

## 1. Research question and boundary

The fixed-operation kernel in [SPEC-003](../specs/SPEC-003-Hierarchical-Transfer-Kernel.md) deliberately restricts transfer to a finite, explicitly organized search space. This is useful for conformance but cannot guarantee that a useful source method is located by the selected perspective. A second organization can make a previously difficult retrieval inexpensive. A third may expose a constraint that neither of the first two represents.

The question is not whether every method should be copied into every index. It is whether selectively maintained organizations can improve qualified method discovery under resource constraints.

This extension does not revise the core specifications. Its plane interfaces, scheduling policy and promotion rules are proposed research interfaces. Operation-changing proposals remain subject to [EXT-001](EXT-001-Beyond-Fixed-Operation-Transfer.md), not the fixed-operation kernel.

## 2. Native computation and organizational computation

Let a canonical method record be M = (S, A, O, B), with a pinned identity and revision. The native plane owns the record, executable implementation references, and domain contracts. An organizational plane owns a perspective-specific mapping of references and relations, not a competing canonical method record.

| Plane family | Primary responsibility | Typical output |
|---|---|---|
| Native | Method expression and execution | Method reference, execution trace |
| Hierarchical | Directional differential relations | Source candidate and relation witness |
| Horizontal discovery | Calling, echoing, grouping | Candidate references and retrieval evidence |
| Contextual | On-demand LLM or domain reasoning | Hypothesis, proposed constraint, candidate |
| Joint constraint | CCC/MDT-style compatibility | PASS, FAIL, UNRESOLVED with witness |
| Evidence and relay | Validation, localization, evolution | Evidence envelope, residual, change proposal |

These are logical responsibilities, not six mandatory services. Several may share one process. Four differential trees may be four indexes within one organizational plane or separate planes if their contracts and lifecycles justify that separation. A perspective is a semantic viewpoint; a plane is an operational organization supporting computation under one or more declared perspectives.

## 3. Three paths to method discovery

1. Native-only: enumerate or directly inspect native records, then apply the existing transfer and validation gates.
2. Native plus second plane: retrieve by an alternative organization, such as an operation invariant or a horizontal capability index, then resolve native references.
3. Native plus multiple planes: route a bounded question to selected organizations, combine returned references, and invoke relevant constraint checks before validation.

The second path is already meaningful. Multi-plane engineering should not require the third path before the second is demonstrably useful.

![Method transfer architecture](../figures/Fig-001-IBMT-Grand-Architecture.png)

The planned figure is an architectural reference, not an experimental result.

## 4. Mountain-Echo Search as horizontal method discovery

A call describes a task or residual rather than enumerating all stored methods. A plane routes it to a selected population. Individuals or groups respond with references, scope and evidence. Responses are grouped and resolved at the native boundary.

A call may be directed to a particular method cluster, a capability population, or a group organized around an invariant. Group calls may amortize routing overhead; individual calls may provide finer localization. Neither strategy dominates without measurement.

A differential tree can control call granularity: begin at a coarse node, refine a promising branch, or broaden a branch when a residual suggests missing coverage. A horizontal index may expose a useful source outside the currently selected cluster. Such a source is a discovery result, not an automatically admitted SPEC-003 proposal.

The choice of which mountain to call is itself a method-planning problem. A bounded policy should record why a plane was selected, the alternatives not called, and the cost of the call. Equal perspective labels do not imply equal retrieval value.

## 5. Minimal plane interface

A proposed logical interface follows. It is not a normative JSON schema.

```text
PlaneDescriptor:
  plane_id, revision, perspective_refs, scope
  native_snapshot_ref, organization_snapshot_ref
  supported_call_types, resource_profile, lifecycle_state

Call:
  call_id, task_ref, context_ref, operation_ref
  query, requested_granularity, budget, deadline_policy
  allowed_snapshot_refs, exposure_policy

Echo:
  call_id, plane_ref, source_method_ref
  relation_or_retrieval_witness, evidence_refs
  scope, unresolved_obligations, resource_usage

ResponseBatch:
  echoes, completion_status, coverage, stop_reason
```

A missing response is not a negative relation witness. Truncated, stale, unavailable and complete responses must remain distinguishable. A plane may abstain. An echo is not a validation certificate.

Resolve all references against the pinned native snapshot. A revision mismatch is unresolved until explicitly reconciled; never silently substitute the newest record. Untrusted LLM output must pass schema and reference resolution before becoming a candidate. Independent LLM generation follows SPEC-004 exposure restrictions; contextual evaluation may see SI candidates but must be separately labeled.

## 6. Cross-plane admission and evidence semantics

For a frozen task T, let D_i(T) be the set of source references returned by plane i. Discovery forms a bounded union D(T) = union_i D_i(T). Retain the set of contributing plane witnesses for each reference.

Source-reference deduplication is distinct from candidate deduplication. After source retrieval, generate target tuples using the applicable kernel. Candidate identity follows SPEC-003; implementation variants and provenance follow SPEC-004.

For fixed-operation transfer, the selected cluster and three role relations remain mandatory. A source found outside the selected cluster requires an explicitly authorized organization or cluster selection and a fresh conformant evaluation. An LLM-only proposal can enter the separately labeled hybrid queue under the common task gate; it cannot masquerade as a hierarchy-admitted proposal.

The joint constraint gate combines applicable mandatory checks: any known FAIL rejects; otherwise any UNRESOLVED blocks formal admission; all PASS permits admission. Independent execution and validation are still required. Retrieval votes cannot override a mandatory constraint. Multiple echoes derived from one underlying record are not independent evidence.

## 7. Bottom-up example: discovering stable deduplication methods

Extend [EX-003](../examples/EX-003-AI-Coding-and-Executable-Method-Learning-Lab.md). The target is stable first-occurrence deduplication by a composite identity key. The native library contains a hash-set scan, a linear identity scan, a nested identity index, and an order-changing sort-based method. The fixed operation requires preserving original first-occurrence order.

A hierarchy index returns the hash and linear scans. A horizontal invariant index returns the hash scan and nested index. A deliberately coarse discovery index also returns the sort-based method. The joint gate rejects the latter because its output order violates the contract. A nested index whose key contract is unknown remains unresolved.

This example illustrates complementary source retrieval, not a claim that any of these algorithms is novel. All valid variants share one target semantic operation; count implementation variants separately from semantic methods.

## 8. Executable synthetic replay

The following Python 3 fixture uses only the standard library. Its indexes and gate facts are manually supplied. It is not a full implementation of SPEC-003 or MES. The oracle uses direct prefix comparison rather than the candidate indexes. Inputs are finite sequences of records represented by (warehouse, SKU, payload) tuples.

```python
from itertools import product
from collections import defaultdict


def key(r):
    return r[:2]


def oracle(xs):
    return [r for i, r in enumerate(xs)
            if not any(key(p) == key(r) for p in xs[:i])]


def hash_scan(xs):
    seen, out = set(), []
    for r in xs:
        if key(r) not in seen:
            seen.add(key(r))
            out.append(r)
    return out


def linear_scan(xs):
    out = []
    for r in xs:
        if all(key(p) != key(r) for p in out):
            out.append(r)
    return out


def nested_index(xs):
    seen, out = defaultdict(set), []
    for w, sku, payload in xs:
        if sku not in seen[w]:
            seen[w].add(sku)
            out.append((w, sku, payload))
    return out


def sorted_variant(xs):
    return hash_scan(sorted(xs, key=key))


native = {'hash': hash_scan, 'linear': linear_scan,
          'nested': nested_index, 'sorted': sorted_variant}
planes = {'hierarchy': ['hash', 'linear'],
          'horizontal': ['hash', 'nested'],
          'coarse': ['sorted', 'nested']}
contracts = {'hash': 'PASS', 'linear': 'PASS',
             'nested': 'PASS', 'sorted': 'FAIL'}


def retrieve(names, budget):
    provenance = defaultdict(set)
    used = 0
    for name in names:
        for ref in planes[name]:
            if used == budget:
                return dict(provenance), used, 'TRUNCATED'
            used += 1
            assert ref in native
            provenance[ref].add(name)
    return dict(provenance), used, 'COMPLETE'


def admit(refs, facts):
    return {r: facts.get(r, 'UNRESOLVED') for r in refs}


alphabet = [('W1', 'A', 0), ('W1', 'A', 1),
            ('W2', 'A', 0), ('W1', 'B', 0)]
cases = [xs for n in range(5) for xs in product(alphabet, repeat=n)]
assert len(cases) == 341
single, _, _ = retrieve(['hierarchy'], 6)
fused, used, status = retrieve(list(planes), 6)
assert set(single) == {'hash', 'linear'}
assert set(fused) == set(native)
assert fused['hash'] == {'hierarchy', 'horizontal'}
assert fused['nested'] == {'horizontal', 'coarse'}
assert used == 6 and status == 'COMPLETE'
verdicts = admit(fused, contracts)
assert verdicts['sorted'] == 'FAIL'
assert admit(['nested'], {})['nested'] == 'UNRESOLVED'
limited, _, status = retrieve(list(planes), 3)
assert status == 'TRUNCATED' and 'nested' not in limited
valid = [r for r, v in verdicts.items() if v == 'PASS']
for r in valid:
    assert all(native[r](xs) == oracle(xs) for xs in cases)
assert any(sorted_variant(xs) != oracle(xs) for xs in cases)
print(f'{len(cases)} inputs; {len(valid)*len(cases)} admitted comparisons passed')
print(f'{len(single)} single-plane references; {len(fused)} fused references')
print('3 admitted variants; 1 rejected; unknown and truncation checks passed')
```

The finite alphabet intentionally contains equal keys with different payloads and identical SKUs in different warehouses. The fixture verifies stable retention and composite identity. It does not test arbitrary object types, concurrency, mutation, or production resource consumption. The gate is supplied rather than inferred, and its rejection is independently illustrated by the sort mutant.

## 9. Cross-plane residual localization

| Observation | Candidate residual | Next probe |
|---|---|---|
| Horizontal-only useful source | Hierarchy coverage gap | Check selected cluster and relation witnesses |
| Same source returned twice | Redundant routing or complementary provenance | Compare marginal retrieval cost |
| Coarse source rejected | Missing order-sensitive constraint | Replay order-changing counterexample |
| Unknown nested contract | Missing identity compatibility evidence | Test composite-key preservation |
| Budget exhausted | Unexplored organization | Resume with pinned snapshot or record truncation |

These are localization hypotheses, not automatic causal diagnoses. A source missing from one plane may be intentionally out of scope. A source returned by several planes may reflect a common upstream artifact. Preserve both positive and negative evidence, including untested candidates.

## 10. Cross-plane organization and CCC/MDT

Single-role trees expose local relations. Joint constraints may connect subject capability, input representation, operation invariant and goal semantics. For stable deduplication, identity projection and order preservation are distinct but jointly necessary obligations. A CCC candidate can express their coupled admissibility; an MDT candidate can index method variants by key representation, ordering obligation and resource regime.

Neither structure should be materialized simply because a cross-plane discrepancy exists. Follow [EXT-002](EXT-002-Perspective-Lifecycle-and-On-Demand-LLM.md) and SPEC-006: localize repeated residuals, qualify scope, compare held-out reuse, account for maintenance, obtain approval and preserve rollback. A constraint may remain a plugin rule without becoming a new plane.

## 11. Candidate operator: CrossPlaneWitnessLift@1

**Inputs:** frozen task, native source reference, plane-specific retrieval witnesses, applicable organization references, remaining budget.

**Preconditions:** resolvable references, compatible snapshots, declared perspective scope, authorized kernel and operation contract.

**Transformation:** resolve and deduplicate source references; retain all distinct witness paths; select an authorized organization or hybrid route; construct target proposals and explicit missing obligations.

**Outputs:** bounded proposal set, provenance, unresolved obligations, coverage and resource ledger.

**Non-authority:** the operator cannot certify semantic equivalence, invent a missing hierarchy relation, promote a method, or authorize execution. It is a candidate operator, not a learned or qualified one. Compare it against simple union-and-filter retrieval before attributing intelligence growth.

## 12. Resource-aware calling and scheduling

A practical scheduler begins with a cheap native or persistent-plane query. It invokes another plane when coverage is inadequate, a residual remains unresolved, or a predeclared exploration allocation permits it. It may use a contextual LLM to recommend the next call, but the recommendation is logged and bounded.

Maintain separate ledgers for index construction, maintenance, calls, echo processing, generation, validation and relay. Duplicate echoes consume resources even if they add no unique source. A validation budget is not a retrieval budget. A plane's marginal value depends on qualified discoveries and costs, not its raw echo count.

Use a deterministic round-robin policy as a baseline; adaptive policies must be evaluated against it under comparable total budgets. Do not infer a global ranking from one task. Stop on budget, task completion or explicit cancellation; report incomplete coverage.

## 13. Comparative research protocol

| Arm | Organization | Purpose |
|---|---|---|
| M0 | Native enumeration | Reference coverage and cost |
| M1 | Hierarchical retrieval | Fixed-operation baseline |
| M2 | Hierarchy + horizontal | Incremental second-plane value |
| M3 | M2 + on-demand contextual plane | Contextual discovery and localization |
| M4 | M3 + qualified joint structures | Growing organizational intelligence |

Freeze task splits, native library, operation contract, oracles, resource units and stopping rules. For M4 compare against the same expanded library without new organization. Include a simple multi-index union baseline. Measure unique validated semantic methods, validated implementation variants, time to first valid result, unresolved obligations, false admissions, cost per qualified discovery, maintenance and held-out performance. Report paired task outcomes and failures, not only averages. Real LLM arms must record model/version, prompts, exposure and stochastic repetitions.

## 14. Conformance and validation roadmap

The following are planned integration checks, not claims of completed implementation:

- MP-01–03: pinned references, stale revision rejection, plane scope enforcement.
- MP-04–06: duplicate echo accounting, provenance preservation, distinct candidate keys.
- MP-07–09: truncation, abstention, missing response semantics.
- MP-10–12: fixed-operation enforcement, authorized cluster selection, hybrid queue separation.
- MP-13–15: joint FAIL precedence, unknown blocking, independent oracle.
- MP-16–18: exposure isolation, resource ledger, rollback of plane changes.

Phase 1: replay two indexes over a small native library. Phase 2: implement pinned plane interfaces and conformance gates. Phase 3: introduce bounded horizontal calling and real LLM comparison. Phase 4: qualify new joint structures and operators on held-out tasks. Phase 5: investigate automated plane discovery and cross-domain relay only after earlier phases close.

## 15. Open residuals and research claims

The architecture hypothesizes that independently organized knowledge can improve discovery and localization without requiring duplication of native computation. The synthetic fixture establishes only the consistency of a small retrieval-and-validation example. Whether the architecture improves useful discovery per resource unit remains open.

Open questions include how to select the next mountain, when to group calls, how to compare perspectives with different granularity, how to localize correlated errors, how to maintain snapshot consistency cheaply, and when a new organization is more valuable than a better query over an existing one. Multi-index retrieval, database secondary indexes, faceted search, analogical retrieval and distributed search are relevant baselines; a systematic related-work review is still required.

## 16. Structural relay and conclusion

Retain the native record, call trace, plane revisions, witnesses, candidate variants, validation evidence, residuals and proposed changes as a relay package. A later research unit should be able to replay the discovery path without reconstructing hidden assumptions. Promote a new plane or operator only through the evidence and governance contract in SPEC-006.

**Organizational plurality is a discovery resource, not a substitute for semantic compatibility or independent validation.**

The long-term objective is not to accumulate as many planes as possible, but to learn which organizations to construct, which to call, and which to retire so that future method learning becomes more effective.

### Related IBMT documents

- [IBMT-004 — Method Clusters and Hierarchical Differential Trees](../papers/IBMT-004-Method-Clusters-and-Hierarchical-Differential-Trees.md)
- [IBMT-006 — Heterogeneous SI–LLM Dual-Plane Method Transfer](../papers/IBMT-006-Heterogeneous-SI-LLM-Dual-Plane-Method-Transfer.md)
- [IBMT-007 — Growing Transfer Intelligence](../papers/IBMT-007-Growing-Transfer-Intelligence-CCC-and-MDT.md)
- [SPEC-004 — SI–LLM Dual Plane and Candidate Fusion](../specs/SPEC-004-SI-LLM-Dual-Plane-and-Candidate-Fusion.md)
- [SPEC-006 — Transfer Residual and Structural Relay](../specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md)
- [EX-006 — Comparative Lab](../examples/EX-006-SI-LLM-Dual-Plane-Comparative-Lab.md)
- [EXT-004 — Method Transfer Scoring and Decision Depth](EXT-004-Method-Transfer-Scoring-and-Decision-Depth.md) (planned)
