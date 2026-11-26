# EX-001 — Bio-Inspired Cat Jumping Transfer

**IBMT — Imitation-Based Method Transfer**  
**Research Project No. 100 · v0.1.0**  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Illustrative, specification-first example; not an animal experiment  
**License:** Apache-2.0

## 1. Purpose

A cat jumping from one surface to another provides an intuitive starting point for investigating how a known method might be transferred to a related situation. The example is deliberately small. It illustrates the distinction between recognizing a structural opportunity, implementing an action, and establishing that the action actually works.

The research question is not whether cats implement differential trees internally. No such biological claim is made. Rather, can an engineering system express an observed method, relax selected equivalence constraints, generate a bounded transfer proposal, and learn from the residual between its prediction and an independent observation?

This example accompanies [IBMT-002](../papers/IBMT-002-From-Imitation-to-Method-Transfer.md), [IBMT-003](../papers/IBMT-003-Subject-SOS-Method-Representation.md), and [IBMT-005](../papers/IBMT-005-Hierarchical-Method-Transfer-MVP-Algorithm.md).

![From imitation to advanced method transfer](../figures/Fig-002-From-Imitation-to-Advanced-Method-Transfer.png)

## 2. From observation to method knowledge

Consider three increasingly informative descriptions:

```text
Cat : ? --Jump--> ?
Cat : Floor --Jump--> ?
Cat : Floor --Jump--> LowPlatform
```

The first expresses a capability, the second adds an initial state, and the third expresses a complete symbolic transition. These are not three equally executable instructions. A capability statement does not specify a landing location or establish that a particular jump is safe.

Under SPEC-001, Operation MUST be constrained, and at least one of Subject, StateA, and StateB MUST be constrained. The question marks above are explanatory shorthand, not serialized wildcard values. A concrete record must distinguish `unknown`, `unspecified`, and `unconstrained`. None is automatically a successful match in the fixed-operation kernel.

For the remainder of the example, all four fields are constrained and resolved to versioned semantic references. The abbreviated identifiers below are pedagogical aliases, not literal SPEC-001 JSON objects.

## 3. A synthetic source method

Define the source method:

```text
M0 = (CatA, FloorPatchA, Jump, LowPlatformA)
```

Assume a fictional observation record E0 supports this transition in a toy world. E0 is a fixture, not an observation of a real animal. The source is eligible under the `validated_only` policy only within the fixture's declared scope. A real implementation must resolve its evidence and source eligibility rather than treating this narrative as evidence.

The operation `Jump@1` denotes a symbolic transition contract. It is not a motor controller, trajectory, force prescription, or guarantee of success. All candidates in this example retain that exact operation identity.

## 4. Four organizational projections

Use a single frozen cluster snapshot C1 and perspective P1. P1 describes symbolic subject categories and surface roles in a fictional environment. It is not a biological taxonomy or a safety classification.

```text
T_S: Subject
  FelineActor
    CatA
    CatB
    CatC
      CatCVariant

T_A: StateA
  StartSurface
    FloorPatchA
      FloorPatchA_Dry
    FloorPatchB
    ElevatedStart
      ElevatedStartA

T_O: Operation
  Locomotion
    Jump
    Walk

T_B: StateB
  LandingSurface
    LowPlatformA
      LowPlatformA_Wide
    LowPlatformB
    NarrowPlatform
      NarrowPlatformA
```

Every indentation edge denotes a declared parent-child relation in the synthetic snapshot. A node has one parent except the root. Each field tree has its own role and unique semantic mapping. In an implementation, every edge requires the context, delta and evidence metadata specified in SPEC-002.

The common cluster anchor is M0; the field roots are organizational concepts, not necessarily observed methods. Additional nodes are declared vocabulary, not automatically validated cluster members. A method cluster and a field tree therefore express different kinds of ancestry.

The native source record remains unchanged when a tree is edited. A changed tree produces a new snapshot, and previous results remain attributable to C1.

## 5. Relation calculus

For a frozen field tree T, let R_T(x,y) pass if x and y are the same resolved versioned object, distinct immediate siblings, or y is a strict descendant of x. The direction is source to target.

| Source | Target | Result | Witness |
|---|---|---|---|
| CatA | CatA | PASS | Same |
| CatA | CatB | PASS | Shared parent FelineActor |
| FloorPatchA | FloorPatchA_Dry | PASS | Downward edge |
| FloorPatchA_Dry | FloorPatchA | FAIL | Reverse direction |
| CatA | CatCVariant | FAIL | Neither sibling nor descendant |
| CatA | UnregisteredActor | UNRESOLVED | Missing mapping |

The last row assumes a valid request with an unresolved semantic mapping at the relation layer; malformed references or invalid snapshots instead produce configuration errors. Sibling followed by descendant does not imply direct admission. No transitive closure of the union of relations is permitted.

## 6. Fixed-operation transfer proposals

For M1 = (S1,A1,O1,B1) and M2 = (S2,A2,O2,B2), the structural predicate is:

```text
H = Same(O1,O2)
    AND R_S(S1,S2)
    AND R_A(A1,A2)
    AND R_B(B1,B2)
```

The actual admission gate also requires source eligibility, task scope, finite target domains and any declared hard joint constraints. For this illustrative table, assume these checks pass except where explicitly indicated.

| ID | Subject | StateA | Operation | StateB | Structural result |
|---|---|---|---|---|---|
| P0 | CatA | FloorPatchA | Jump | LowPlatformA | PASS: imitation |
| P1 | CatB | FloorPatchA | Jump | LowPlatformA | PASS: subject sibling |
| P2 | CatA | FloorPatchA_Dry | Jump | LowPlatformA_Wide | PASS: two descendants |
| P3 | CatB | FloorPatchB | Jump | LowPlatformB | PASS: three siblings |
| P4 | CatCVariant | FloorPatchA | Jump | LowPlatformA | FAIL: subject relation |
| P5 | CatA | FloorPatchA | Walk | LowPlatformA | FAIL: operation mismatch |
| P6 | CatA | FloorPatchA | Jump | NarrowPlatformA | FAIL: landing relation |

P0 is the all-Same limiting case, not a newly discovered method. P1–P3 are nontrivial structural transfer proposals, not validated methods. P4 and P6 are rejected by this particular source and snapshot, not proven impossible. P5 belongs to the deferred operation-transfer problem.

## 7. Bounded generation laboratory

Define a finite target domain for each variable field:

```text
S = [CatA, CatB, CatCVariant]
A = [FloorPatchA, FloorPatchA_Dry, FloorPatchB]
B = [LowPlatformA, LowPlatformA_Wide, LowPlatformB, NarrowPlatformA]
O = Jump@1
```

There are 3 × 3 × 4 = 36 target bindings. Under the declared tree alone, two subject values, three initial states and three landing states pass, giving 18 structural admissions: one imitation and 17 nontrivial transfers. This count assumes complete traversal, no additional joint constraints and one eligible source. It does not predict execution success.

```python
# Explanatory pseudocode; use SPEC-003 for the runtime contract.
for target in deterministic_product(S, A, B):
    if not budget.can_continue():
        return partial_result(search_complete=False)
    result = evaluate_pair(M0, bind(target, Jump), snapshot, task, budget)
    archive_relation_witnesses(result)
    if result.status == 'PASS':
        emit_or_merge_candidate(result)
    elif result.status == 'UNRESOLVED':
        archive_residual(result)
```

The runtime must charge actual work according to SPEC-003, not merely count accepted candidates. A truncated traversal cannot be described as exhaustive. Deduplication of a target binding must preserve all contributing source paths.

## 8. The missing joint constraint

The most important feature of this example is that P3 can pass all three field relations while failing a joint feasibility condition. A subject category, starting surface category and landing surface category do not individually determine whether their combination is feasible.

To make this point testable without animal experimentation, define a fictional discrete world. Let each subject have an abstract capability budget q and each start/landing pair have an abstract transition cost d. These are dimensionless invented numbers, not physical measurements, animal abilities or recommended jumping distances.

```text
q(CatA) = 3
q(CatB) = 2

d(FloorPatchA, LowPlatformA) = 2
d(FloorPatchA_Dry, LowPlatformA_Wide) = 1
d(FloorPatchB, LowPlatformB) = 3
```

The toy oracle returns true exactly when d <= q, provided both values are defined. Missing values yield an inconclusive result. This is a stipulated rule of the synthetic world, not a model of real jumping.

| Proposal | Structural admission | Toy oracle expectation |
|---|---|---|
| P0 | PASS | true (2 <= 3) |
| P1 | PASS | true (2 <= 2) |
| P2 | PASS | true (1 <= 3) |
| P3 | PASS | false (3 > 2) |

These are analytically derived fixture expectations, not reported experimental outcomes. To test an implementation, freeze the fixture, run the candidate executor independently of the oracle, and compare its observed output against the expected transition contract. If a candidate claims successful transition and a trusted observation contradicts it, the claim is falsified within the fixture scope. A missing executor or missing oracle is not falsification.

The joint constraint is intentionally omitted from the initial structural gate to demonstrate a residual. Once independently qualified and published, it may be introduced as an explicit joint constraint in a later snapshot. Historical P3 admission remains PASS under C1.

## 9. Evidence and closure

Following SPEC-005, freeze the validation claim, candidate variant, scope, cases, oracle version and resource budget before execution. Preserve actual observations separately from expected values. Use VALIDATED, FALSIFIED, INCONCLUSIVE and NOT_TESTED according to the evidence contract.

A successful toy transition supports only the declared symbolic contract. It cannot establish real-world safety, general feline capability or a universal method. No live-animal testing is required or proposed. Do not use this example to direct an animal to jump or to select a physical jumping distance.

A positive episode might support the reuse of a particular structural path. A negative episode might identify a missing joint constraint. Both require provenance and a versioned scope. Neither automatically authorizes promotion to the native method library.

## 10. From residual to candidate CCC

For P3, the discrepancy is localized initially to the gap between structural admission and the toy feasibility claim. A candidate explanation is the relationship among subject capability, initial state and landing state. In the toy world, the stipulated oracle supplies the relevant rule; in a real research setting, alternative explanations would require independent probing.

A possible CCC interface is:

```text
Inputs: Subject, StateA, StateB, Context
Required evidence: capability and transition-cost bindings
Constraint: cost(StateA, StateB, Context) <= capability(Subject, Context)
Output: PASS | FAIL | UNRESOLVED
Scope: fictional discrete jump world, oracle version 1
```

This is a proposed local coordination constraint, not a redefinition of CCC. An MDT or additional perspective could organize transitions by the residual-relevant capability/cost relation rather than surface labels alone. Persisting such an organization requires evidence of reuse value, maintenance cost and held-out performance.

A candidate transfer operator could retrieve sibling subjects and landing surfaces, then apply the qualified joint constraint. Its output remains a proposal. It must not silently replace the original kernel or claim validity outside its declared scope.

## 11. Heterogeneous SI–LLM extension

In a separate experiment, provide the same frozen task, operation, finite vocabulary and permitted common knowledge to SI and LLM generators. Do not reveal current SI candidates to the independent LLM generator. Freeze both outputs before contextual evaluation.

An LLM might suggest that surface relations alone are insufficient, or propose a target outside the admitted hierarchy but inside the task domain. Such suggestions are hypotheses. A candidate rejected by the SI hierarchy may still enter the hybrid queue if it satisfies the common hard constraints. A candidate outside the finite task domain cannot enter merely because it was suggested by an LLM.

Use exact semantic keys for set fusion, preserve implementation variants and provenance, and record shared, SI-only and LLM-only candidates. Agreement is not validation. The evaluator may suggest probes but must not serve as the sole independent oracle.

No LLM run is reported here. The comparison protocol belongs to [EX-006](EX-006-SI-LLM-Dual-Plane-Comparative-Lab.md).

## 12. Minimal conformance checklist

| Test | Expected behavior |
|---|---|
| C01 | Capability-only record is well formed but not eligible for complete pair transfer |
| C02 | Missing fields are not wildcards |
| C03 | Exact imitation is admitted and labeled separately |
| C04 | Immediate sibling is admitted |
| C05 | Strict downward descendant is admitted |
| C06 | Reverse descendant is rejected |
| C07 | Sibling-plus-descendant path is not automatically admitted |
| C08 | Operation change is rejected |
| C09 | Missing mapping is unresolved, not a positive relation |
| C10 | Full structural enumeration produces 18 admissions from 36 bindings |
| C11 | Budget interruption reports incomplete search |
| C12 | P3 remains structurally admitted under C1 despite its negative toy expectation |
| C13 | Missing oracle evidence cannot establish falsification |
| C14 | Publishing a new constraint does not mutate historical records |
| C15 | Hybrid-only candidate retains distinct admission provenance |

These are expected conformance outcomes. The table does not assert that the IBMT runtime has been implemented or tested.

## 13. Reproducible arithmetic reference

The following self-contained Python snippet checks only the combinatorial and toy-oracle expectations. It does not implement the semantic registry, evidence contract or complete transfer kernel.

```python
from itertools import product

S = ['CatA', 'CatB', 'CatCVariant']
A = ['FloorPatchA', 'FloorPatchA_Dry', 'FloorPatchB']
B = ['LowPlatformA', 'LowPlatformA_Wide', 'LowPlatformB', 'NarrowPlatformA']
accepted = [t for t in product(S, A, B)
            if t[0] in S[:2] and t[2] in B[:3]]
assert len(list(product(S, A, B))) == 36
assert len(accepted) == 18
assert sum(t == (S[0], A[0], B[0]) for t in accepted) == 1
q = {'CatA': 3, 'CatB': 2}
d = {(A[0], B[0]): 2, (A[1], B[1]): 1, (A[2], B[2]): 3}
def oracle(s, a, b):
    if s not in q or (a, b) not in d:
        return None
    return d[a, b] <= q[s]
assert [oracle(*t) for t in [(S[0], A[0], B[0]),
                            (S[1], A[0], B[0]),
                            (S[0], A[1], B[1]),
                            (S[1], A[2], B[2])]] == [True, True, True, False]
```

## 14. Relay to digital method learning

The cat example supplies the conceptual skeleton, not the preferred first production domain. Replace the subject and surface vocabulary with data structures, preconditions and postconditions; replace the symbolic jump with a fixed algorithmic operation; replace the fictional feasibility oracle with an independently implemented reference computation.

This is the transition to [EX-002 — Binary Search Method Transfer Lab](EX-002-Binary-Search-Method-Transfer-Lab.md). Comparator consistency, ordering assumptions and boundary conditions become concrete counterparts of the joint compatibility residual. Generic reuse of an already implemented algorithm must still be distinguished from discovery of a previously unstored method.

The digital-first strategy allows the research team to investigate method learning without first solving the complete physical-world modeling problem.

## 15. Explicit leftovers and research invitation

- Automatic construction of method-relevant trees from observations.
- Selection among competing perspectives and cross-cluster transfer.
- Operation substitution, composition and advanced hybrid generation.
- Independent qualification of reusable CCC, MDT and transfer operators on held-out tasks.
- Empirical comparison with retrieval, imitation and unconstrained substitution baselines.
- Any biological interpretation or embodied implementation, which requires separate domain expertise and evidence.

Readers are invited to replace the toy fixture with a reproducible digital domain while preserving the separation of structural admission, execution, validation and structural relay.

## 16. Specification map

- [SPEC-001 — Subject-SOS Method Schema](../specs/SPEC-001-Subject-SOS-Method-Schema.md)
- [SPEC-002 — Method Cluster and Differential Tree Schema](../specs/SPEC-002-Method-Cluster-and-Differential-Tree-Schema.md)
- [SPEC-003 — Hierarchical Transfer Kernel](../specs/SPEC-003-Hierarchical-Transfer-Kernel.md)
- [SPEC-004 — SI–LLM Dual Plane and Candidate Fusion](../specs/SPEC-004-SI-LLM-Dual-Plane-and-Candidate-Fusion.md)
- [SPEC-005 — Execution, Validation and Evidence Contract](../specs/SPEC-005-Execution-Validation-and-Evidence-Contract.md)
- [SPEC-006 — Transfer Residual and Structural Relay](../specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md)

## 17. Conclusion

Imitation preserves a known configuration. Hierarchical transfer relaxes selected equivalence constraints while retaining a fixed operation. Validation exposes the difference between structural opportunity and actual applicability. Residual localization can then suggest new coordination constraints, differential organizations and reusable transfer operators.

The long-term research objective is not to teach a computer how a cat jumps. It is to investigate how a system can become better at discovering, validating and transferring methods by learning from its own transfer experiences.
