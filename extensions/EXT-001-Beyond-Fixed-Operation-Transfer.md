# EXT-001 — Beyond Fixed-Operation Transfer

**Subtitle:** From Hierarchical Method Transfer to Contract-Governed Operation Transformation  
**Project:** Imitation-Based Method Transfer (IBMT), Research Project No. 100  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Research initiation:** 2026-11-26  
**Status:** Exploratory extension; not a normative MVP specification or empirical report  
**License:** Apache-2.0

## Abstract

The first IBMT kernel preserves the operation of a source method while transferring its subject, initial state and terminal state through scoped hierarchical relations. This restriction provides a tractable entry point into method learning. This extension investigates a subsequent relaxation: treating the operation itself as an object of discovery, transformation and composition. We propose a staged architecture in which operation-tree retrieval generates candidates, directional contract relations establish admissibility, domain plugins discharge execution and validation obligations, and structural relay qualifies reusable transformation operators. The central distinction is between a change of implementation under an unchanged operation contract and a genuine change of operation semantics. A small executable digital fixture illustrates why operation similarity alone is insufficient, and why the validity of a composition depends on intermediate-state compatibility. The long-term hypothesis is that accumulated, qualified operation transformations may contribute to growing method intelligence. No modification of the fixed-operation MVP or claim of autonomous method discovery is made.

## 1. The next controlled relaxation

IBMT begins with imitation, then relaxes equivalence constraints on the non-operation fields of a method. Let a complete method be

$$M=(S,A,O,B).$$

The fixed-operation kernel admits a target only when the operation reference is unchanged, the three directional relations pass, and the common task constraints pass:

$$O_2=O_1,\qquad R_S(S_1,S_2)\land R_A(A_1,A_2)\land R_B(B_1,B_2).$$

See [IBMT-005](../papers/IBMT-005-Hierarchical-Method-Transfer-MVP-Algorithm.md) and [SPEC-003](../specs/SPEC-003-Hierarchical-Transfer-Kernel.md). This is deliberately not a general method synthesis algorithm.

The next research question is whether we can permit

$$ (S_1,A_1,O_1,B_1)\rightarrow(S_2,A_2,O_2,B_2) $$

without losing the ability to explain, bound and validate the transformation. The objective is not unrestricted substitution of verbs. It is a controlled expansion of the method-generation space.

![From imitation to advanced method transfer](../figures/Fig-002-From-Imitation-to-Advanced-Method-Transfer.png)

## 2. Operation identity and granularity

An operation is a versioned semantic contract at a declared granularity, not a display name. Its definition may include input and output types, preconditions, postconditions, effects, failure semantics and resource or safety constraints. Unknown contract elements remain explicit gaps.

The same operation may have several implementations. For example, linear scan and lower-bound binary search can both implement `FindFirstEqual@1` over a sorted sequence. Changing between these implementations is not necessarily an operation-reference change. Conversely, changing from first-match to last-match semantics changes the observable obligation even if most of the implementation is reused.

| Change | Classification at the declared contract granularity |
|---|---|
| Replace a loop with an equivalent library call | Implementation substitution |
| Adapt a comparator while preserving the declared equality and result contract | Fixed-operation transfer or implementation adaptation |
| Change first-match to last-match result semantics | Operation-contract transformation |
| Replace a query with a state-mutating update | Different effects; separate authorization and task contract required |
| Combine two operations into a pipeline | Composite operation candidate with its own contract |

Granularity is part of the registry and must be pinned before comparison. A low-level operation may be an implementation step of a higher-level operation. That containment is not a proof of substitutability. See [SPEC-001](../specs/SPEC-001-Subject-SOS-Method-Schema.md).

## 3. Operation relations are directional and contextual

The operation differential tree already exists in [SPEC-002](../specs/SPEC-002-Method-Cluster-and-Differential-Tree-Schema.md). In the MVP it is an organizational resource, not permission to change the fixed operation.

In this extension, the tree may retrieve same, sibling and descendant operation references. These relations are retrieval witnesses only. A sibling can have incompatible output semantics; a descendant can require stronger preconditions. A common ancestor is not evidence of behavioral equivalence.

Define a separate contract relation `C_O(source, target, task, adapter)` returning PASS, FAIL or UNRESOLVED. A PASS means the declared transformation obligations have been established for the proposal gate, not that execution has succeeded. The relation may use a versioned proof, a trusted domain rule or an explicitly scoped compatibility assertion. An LLM explanation alone is not a contract proof.

Useful candidate relation kinds include:

- `PRESERVES_CONTRACT`: equivalent observable behavior in the declared scope; normally an implementation substitution if the canonical operation is unchanged.
- `REFINES_CONTRACT`: stronger guarantees under compatible input and effect obligations.
- `ADAPTS_CONTRACT`: an explicit adapter or changed task obligation is necessary.
- `COMPOSES_CONTRACT`: a new operation is proposed from a sequence or graph of existing operations.
- `UNKNOWN_RELATION`: the necessary contract evidence is missing.

These labels are proposed research vocabulary, not new SPEC-002 edge types. They are not generally symmetric or transitive. Even a chain of locally valid adaptations requires an end-to-end contract check.

## 4. Contract calculus and proof obligations

Write an operation contract as `C=(Pre, Post, Effects, Failures, Scope)`. For a target implementation to substitute for a required contract on the task domain, a sufficient logical condition in a simple total-correctness setting is:

$$Pre_{task}\Rightarrow Pre_{target},$$
$$Pre_{task}\land Post_{target}\Rightarrow Post_{task}.$$

Termination, permitted effects, failure behavior and resource constraints must also be checked. Postconditions are predicates over relevant before/after states, not merely output types. These implications are obligations, not automatic consequences of tree position. In nondeterministic settings they must cover all permitted outcomes, not just a successful trace.

If an adapter maps input or output representations, the implications must be expressed through that mapping. An adapter must preserve the relevant semantics and account for its own effects, failure modes and cost. An unproved mapping is UNRESOLVED.

A task may intentionally request a different result from the source operation. In that case the target need not satisfy the old result contract; it must satisfy the new, independently declared task contract. The transformation witness explains what is preserved, what is changed and why the source is relevant. It does not redefine the task after seeing a candidate.

## 5. A staged research roadmap

| Stage | Relaxation | Principal new obligation |
|---|---|---|
| 0 | Exact imitation | Canonical identity and scope |
| 1 | Fixed-operation hierarchical transfer | Three-role relations and joint constraints |
| 2 | Alternative operation references | Target contract and directional transformation witness |
| 3 | Operation plus bounded adapter | Adapter semantics and composed effects |
| 4 | Bounded operation composition | Intermediate-state and end-to-end contracts |
| 5 | Learned transformation grammar | Independent qualification and held-out utility |

Stages 0–1 remain the v0.1.0 normative kernel. Stages 2–5 are proposed experiments. Each should be implemented only after the preceding closure is reproducible. An unsuccessful stage is a useful research result, not a reason to silently relax the gate.

## 6. An operation-transfer task envelope

A separate extension request should pin the registry, method, evidence and organizational snapshots; task context; target contract; finite allowed domains for all four roles; source eligibility; permitted transformation kinds; adapter registry; and generation, validation and diagnostic budgets.

A source remains a complete, eligible native method. The target must resolve all four bindings under SPEC-001. The fixed-operation cluster of SPEC-002 remains intact: cross-operation retrieval may consult multiple pinned clusters through a separate index, but must not insert foreign-operation members into a fixed-operation cluster. A missing mapping is unresolved rather than a wildcard.

The proposed extension admission predicate is

$$R_S\land R_A\land R_B\land C_O\land J_{S,A,O,B}\land H_{task}.$$

Here `J` denotes joint compatibility and `H` denotes hard task constraints. Operation-tree retrieval supplies provenance for `C_O` but cannot replace it. Any known FAIL rejects the proposal; otherwise any unresolved obligation yields UNRESOLVED. Only all-PASS candidates enter the extension validation queue. The target operation must be explicitly permitted by the frozen task. The original SPEC-003 result remains unchanged.

A transformation record should contain source and target method references, operation references and revisions, relation kind, preserved and changed obligations, adapter references, scope, evidence references, outstanding obligations, and provenance. This is a logical interface proposal; a standalone exchange schema is deferred.

## 7. Bounded generation and method grammar

A useful starting grammar, related to generative method control engineering, is:

```text
M' := TransferFields(M)
    | TransformOperation(M, delta)
    | Adapt(M, adapter, delta)
    | Compose(M1, M2, delta)
```

`delta` is a typed change description, not arbitrary executable text. Every production has explicit input and output contracts. Composition is a proposal, not a guarantee of executable sequencing.

A reference search may enumerate a finite operation domain and bounded adapter list, then evaluate the remaining role domains and joint constraints. The raw Cartesian bound is `|S| * |A| * |O| * |B|` per source before adapters. Composition of up to `k` operations from a library of size `n` adds up to `sum(n**i for i in 1..k)` ordered sequences before pruning. This motivates a small depth bound, contract-indexed retrieval, duplicate suppression and explicit work accounting.

```text
for source in eligible_sources_in_stable_order:
    for target in bounded_target_tuples:
        charge_work_or_stop()
        witness = retrieve_operation_relation(source.O, target.O)
        checks = evaluate_roles_contract_and_joint_constraints(
            source, target, witness, frozen_task)
        if any_FAIL(checks): archive_rejection()
        elif any_UNRESOLVED(checks): archive_residual()
        else: commit_candidate_with_witness()
return candidates, diagnostics, coverage, stop_reason
```

Budget exhaustion is not rejection. No unfinished candidate is counted as decided. Preserve all distinct source paths for a canonical target key, and distinguish method identity from implementation identity. An optimized search must be compared with an exhaustive finite reference on small fixtures.

## 8. Bottom-up example: first-match to last-match

The source operation `FindFirstEqual@1` returns the first matching index or `None`. The target `FindLastEqual@1` returns the last matching index or `None`. Both accept a finite nondecreasing integer sequence and an integer query. Both are read-only. Their operation-tree sibling relation is plausible but insufficient for substitution.

On `[1,2,2,2,4]` with query `2`, the first-match result is `1` and the last-match result is `3`. The source algorithm is not a valid implementation of the new task without transformation.

A candidate transformation changes the binary-search boundary rule from lower bound to upper bound, then checks the predecessor. The preserved elements are ordered search, interval reduction, absence semantics and read-only behavior. The changed element is the terminal index obligation. The independent oracle enumerates matching indices and selects the last one.

This is a known algorithmic adaptation, not a novel search algorithm. The research opportunity is to discover and qualify the transformation as a reusable operator, rather than hard-code this one example and claim learning.

## 9. Composition and intermediate-state compatibility

For `O1; O2`, the first operation's guaranteed terminal state must establish the second operation's precondition for every permitted successful outcome. Failure handling must be explicit. A simple sufficient condition is

$$Pre_1\land Post_1\Rightarrow Pre_2.$$

The composite must also satisfy the final task contract, including effects, termination and resource obligations. A matching type alone is insufficient.

For example, `FilterNonnegative` preserves the order of retained integers, but does not establish sortedness on arbitrary input. Composing it with binary search therefore fails the intermediate-state obligation on unsorted input. `SortAscending` can establish sortedness, but changes index semantics. A search result in the sorted sequence cannot silently be interpreted as an index in the original sequence. A task asking for original indices requires an explicit mapping and tie-breaking contract.

Composition should first be explored as a short acyclic sequence. Branching, loops, retries, rollback and concurrent effects are deferred to a later TaskGraph-to-ActionGraph extension with explicit CDE-style state and delta governance.

## 10. Executable reference fixture

The following standard-library Python fixture checks the local boundary transformation and illustrates a three-valued intermediate-state gate. It is not an implementation of SPEC-003 or a learned operator. The finite input space consists of nondecreasing sequences of length 0–5 over three integer values and five queries.

```python
from itertools import combinations_with_replacement


def boundary(xs, q, upper=False):
    lo, hi = 0, len(xs)
    while lo < hi:
        mid = (lo + hi) // 2
        if xs[mid] < q or (upper and xs[mid] == q):
            lo = mid + 1
        else:
            hi = mid
    return lo


def first(xs, q):
    i = boundary(xs, q)
    return i if i < len(xs) and xs[i] == q else None


def last(xs, q):
    i = boundary(xs, q, upper=True) - 1
    return i if i >= 0 and xs[i] == q else None


def oracle(xs, q, take_last):
    matches = [i for i, x in enumerate(xs) if x == q]
    return matches[-1 if take_last else 0] if matches else None


comparisons = 0
for n in range(6):
    for xs in combinations_with_replacement(range(3), n):
        for q in range(-1, 4):
            assert first(xs, q) == oracle(xs, q, False)
            assert last(xs, q) == oracle(xs, q, True)
            comparisons += 2
assert comparisons == 560
assert first([1, 2, 2, 2, 4], 2) == 1
assert last([1, 2, 2, 2, 4], 2) == 3
assert first([1, 2, 2, 2, 4], 2) != oracle([1, 2, 2, 2, 4], 2, True)

# Explicit, illustrative contract facts; not inferred from samples.
def composition_gate(sorted_guarantee, index_mapping_ok):
    obligations = (sorted_guarantee, index_mapping_ok)
    if False in obligations:
        return 'FAIL'
    if None in obligations:
        return 'UNRESOLVED'
    return 'PASS'

assert composition_gate(False, True) == 'FAIL'
assert composition_gate(True, False) == 'FAIL'
assert composition_gate(True, None) == 'UNRESOLVED'
assert composition_gate(True, True) == 'PASS'
assert composition_gate(None, False) == 'FAIL'
xs = [2, -1, 1]
assert [x for x in xs if x >= 0] == [2, 1]
assert sorted(xs).index(2) != xs.index(2)
print(f'{comparisons} oracle comparisons; all assertions passed')
```

The fixture performs 560 oracle comparisons (56 sequences × 5 queries × 2 result contracts), including empty sequences, duplicates and absent queries. It also checks the deliberate first/last mismatch, two composition counterexamples and five gate decisions. The gate facts are manually supplied; the fixture does not prove arbitrary contract implications or validate unsorted inputs as legal binary-search inputs. Finite agreement does not establish correctness over all sequences or complexity bounds.

## 11. Heterogeneous SI–LLM discovery

The SI plane may retrieve operation siblings, known contract transformations and bounded compositions. An independent LLM plane may propose alternative operations, adapters or decompositions under the same frozen target task. Both must use the same resolved target contract and permitted operation domain for comparison.

As in [SPEC-004](../specs/SPEC-004-SI-LLM-Dual-Plane-and-Candidate-Fusion.md), independent generation must precede exposure to the other plane's current proposals. A contextual evaluator may subsequently identify missing obligations or propose probes. Neither evaluator agreement nor a shared candidate constitutes independent validation.

An LLM-only candidate outside the permitted operation domain belongs in a separate exploratory task-revision queue. It cannot enter the current validation queue by rewriting the task. A candidate within the domain but outside the SI hierarchy may enter the hybrid queue if it satisfies the extension's common hard and contract gates. Preserve the SI result, hybrid admission result and implementation variant identities separately.

## 12. Residuals and structural growth

Operation changes expose new localization opportunities:

| Observation | Candidate residual hypothesis | Discriminating probe |
|---|---|---|
| Sibling operation returns a different result | Contract granularity or output semantics | Duplicate-element counterexample |
| Target requires stronger preconditions | Missing compatibility constraint | Boundary input violating the stronger condition |
| Adapter loses information | Representation mapping defect | Round-trip or semantic preservation check |
| Composition fails at a boundary | Intermediate-state incompatibility | Replay the intermediate state against the next precondition |
| Correct result with forbidden mutation | Effect-contract defect | Independent before/after observation |
| Candidate not reached | Retrieval or budget limitation | Controlled exhaustive small-domain replay |

These are hypotheses, not established causes. Map observations to the existing SPEC-005 evidence categories and use [SPEC-006](../specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md) for localization, qualification and publication. No new mandatory residual codes are introduced here.

A repeated compatibility residual may motivate a CCC linking operation, subject capability and state obligations, or an MDT organizing operation transformations by multiple perspectives. The value of such a structure must be tested against a simpler contract index. A more elaborate organization is not automatically more intelligent.

## 13. Candidate transfer operators

`BoundarySelectionLift@1` is a proposed transformation operator. Its input is a validated ordered-search implementation, a target extremal-match contract and evidence that the ordering/equality semantics are compatible. Its transformation changes the boundary selection and terminal index rule while preserving interval reduction. Its output is a new implementation proposal and explicit proof obligations. It must not be applied to arbitrary predicates without establishing monotonicity of the boundary predicate.

`ContractCompositionLift@1` is a second candidate operator. It accepts a bounded sequence of resolved operation contracts, checks intermediate-state obligations, derives a candidate composite contract and emits an execution plan with evidence requirements. Unknown intermediate guarantees remain unresolved. The operator itself is not execution authorization.

Both are hand-designed research candidates. Qualification requires independent tests on tasks not used to formulate the operator, regression checks, resource accounting and versioned publication. A successful example is insufficient to promote either operator to the validated library.

## 14. Comparative validation design

Use a frozen corpus of operation-transfer tasks, with development and held-out partitions separated by transformation family where feasible. Compare exact imitation, fixed-operation SI, bounded unconstrained operation substitution, contract-governed operation transfer, independent LLM generation and dual-plane fusion. Include ordinary generic programming, existing algorithm templates and standard contract-based composition as strong baselines.

Measure unique validated semantic methods and implementation variants separately; report proposal coverage, false admission, unresolved obligations, cost to first validated candidate, total generation and verification costs, and organization maintenance costs. Match budgets or report cost-performance curves rather than assuming equal token counts and SI work units are equivalent.

To test growth, compare an unchanged library, an expanded method library without learned operators, and the same expanded library with qualified operators. Freeze held-out tasks before qualification. Report negative and inconclusive results, including cases where an existing generic method makes the extension unnecessary.

## 15. Testable hypotheses and falsification conditions

- **H-EXT1-A:** Contract-governed retrieval yields fewer invalid proposals than bounded unconstrained substitution at comparable coverage and cost. Falsified in the tested setting if it fails to improve the trade-off.
- **H-EXT1-B:** Operation-tree retrieval reduces search work relative to a flat contract index without losing useful candidates. Falsified if the index performs equally well or better under matched conditions.
- **H-EXT1-C:** Qualified transformation operators improve held-out discovery beyond method accumulation alone. Falsified if the improvement disappears under strong reuse baselines or after maintenance cost is included.
- **H-EXT1-D:** Independent LLM generation contributes validated operation transformations not reached by SI within a declared budget. Falsified in the tested setting if no such contribution is observed; broader claims require additional domains and trials.

These are proposed hypotheses, not empirical conclusions. The local fixture only tests a small known transformation and explicit gate behavior.

## 16. Explicit leftovers and relay invitation

The extension leaves automatic operation-contract extraction, general implication proving, semantic equivalence across granularities, cross-cluster indexing, effect systems, adapter synthesis, composite failure semantics, cyclic planning, scoring and autonomous grammar growth open. Physical execution remains subject to domain-specific safety and authorization; symbolic admission is never physical authorization.

The next practical relay should implement one bounded operation-transform family with an independent oracle, then compare it against generic reuse and flat enumeration. Preserve the original fixed-operation runtime as a baseline. Do not begin with unrestricted composition or an exhaustive operation ontology.

The proposed contribution is a research path from imitation through controlled operation transformation to reusable method-generation intelligence. Its success depends on evidence that the transformation mechanisms improve future discovery, not on the number of operations or trees stored.

## Related IBMT documents

- [IBMT-002 — From Imitation to Method Transfer](../papers/IBMT-002-From-Imitation-to-Method-Transfer.md)
- [IBMT-007 — Growing Transfer Intelligence](../papers/IBMT-007-Growing-Transfer-Intelligence-CCC-and-MDT.md)
- [IBMT-010 — From Method Transfer to Growing Method Intelligence](../papers/IBMT-010-From-Method-Transfer-to-Growing-Method-Intelligence.md)
- [SPEC-003 — Hierarchical Transfer Kernel](../specs/SPEC-003-Hierarchical-Transfer-Kernel.md)
- [SPEC-005 — Execution, Validation and Evidence Contract](../specs/SPEC-005-Execution-Validation-and-Evidence-Contract.md)
- [EX-002 — Binary Search Lab](../examples/EX-002-Binary-Search-Method-Transfer-Lab.md)
- [EX-006 — Dual-Plane Comparative Lab](../examples/EX-006-SI-LLM-Dual-Plane-Comparative-Lab.md)
- [EXT-002 — Perspective Lifecycle and On-Demand LLM](EXT-002-Perspective-Lifecycle-and-On-Demand-LLM.md) (planned)
