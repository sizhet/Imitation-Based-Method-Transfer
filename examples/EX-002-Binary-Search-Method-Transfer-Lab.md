# EX-002 — Binary Search Method Transfer Lab

**IBMT — Imitation-Based Method Transfer**  
**Research Project No. 100 | v0.1.0 | Sizhe Tan & GPT-Obot**  
**Status:** Reference laboratory; specification-first; Apache-2.0 repository.

## 1. Purpose

This laboratory moves from the illustrative animal-inspired example to a controllable digital environment. It tests whether a fixed-operation hierarchical transfer can propose a method for a new ordered-data context, whether an independent oracle can validate its implementation, and whether failures can expose reusable compatibility constraints.

Binary search is deliberately familiar. The objective is not to invent binary search or claim that generic programming is new intelligence. It is to make the discovery, admission, execution, falsification and relay path observable. A known generic implementation is a strong baseline, not a discovery attributable to IBMT.

## 2. Prerequisites and reading map

- [EX-001](EX-001-Bio-Inspired-Cat-Jumping-Transfer.md): illustrative structural transfer.
- [SPEC-001](../specs/SPEC-001-Subject-SOS-Method-Schema.md): method records.
- [SPEC-002](../specs/SPEC-002-Method-Cluster-and-Differential-Tree-Schema.md): organization.
- [SPEC-003](../specs/SPEC-003-Hierarchical-Transfer-Kernel.md): admission.
- [SPEC-004](../specs/SPEC-004-SI-LLM-Dual-Plane-and-Candidate-Fusion.md): optional hybrid discovery.
- [SPEC-005](../specs/SPEC-005-Execution-Validation-and-Evidence-Contract.md): validation.
- [SPEC-006](../specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md): learning and relay.

The compact tables and Python fixtures below are local laboratory projections, not serialized instances of the full SPEC schemas.

## 3. Freeze the operation contract

`FindFirstEqual@1` returns the smallest index whose key is equivalent to the query under a declared comparator, or `-1` when no such index exists. The input is a finite random-access sequence sorted in nondecreasing order under that same comparator. Empty sequences are legal. Duplicate keys are legal. Equality is comparator equivalence, not necessarily object identity or language-level equality.

The comparator must be deterministic and define a total preorder over the accepted keys and query. Its strict relation must be transitive and its equivalence classes consistently ordered. NaN and incomparable mixed types are excluded from the initial numeric domain. Inputs and comparator semantics must remain stable during execution. Invalid inputs are rejected at the domain boundary; they are not ordinary search misses.

The source implementation is binary search for the lower bound, followed by an equivalence check. Changing the output to insertion position, arbitrary match or approximate nearest neighbor changes the operation contract and is outside this experiment.

## 4. Subject-SOS representation

| Field | Source binding | Target example |
|---|---|---|
| Subject S | IntegerSearchAgent | TimestampSearchAgent |
| StateA A | SortedIntegerQuery | SortedTimestampQuery |
| Operation O | FindFirstEqual@1 | FindFirstEqual@1 |
| StateB B | IntegerFirstMatchResult | TimestampFirstMatchResult |

The Subject denotes a computational capability profile, not a physical agent. StateA includes the input and query contract; StateB includes the result contract. These are semantic type bindings, not individual input values. Each target still requires an implementation and validation evidence.

## 5. Four organizational trees

```text
SearchAgent
  IntegerSearchAgent
  FloatSearchAgent
  StringSearchAgent
  TimestampSearchAgent
  HashLookupAgent
OrderedQuery
  SortedIntegerQuery
  SortedFloatQuery
  SortedStringQuery
  SortedTimestampQuery
  SortedDescendingIntegerQuery
SearchOperation
  FindFirstEqual@1
  FindInsertionPoint@1
FirstMatchResult
  IntegerFirstMatchResult
  FloatFirstMatchResult
  StringFirstMatchResult
  TimestampFirstMatchResult
```

These are manually authored, method-relevant perspectives. The inclusion of a hash lookup agent and descending query as siblings is deliberately coarse: it creates structural false positives that a domain constraint must resolve. A separate unsorted-query branch is not a sibling of the source. Tree membership is not a proof of capability. The operation tree is retained for organization but operation substitution is prohibited.

## 6. Structural admission and candidate space

For source x and target y, use Same, immediate distinct Sibling, or strict Descendant(y of x), with no transitive closure of the union. Require fixed operation identity and the AND of S, A and B relations. Missing mappings are unresolved, not wildcards.

A bounded fixture with five subject choices, five input choices, four result choices and one operation has 100 raw tuples. All 100 pass the deliberately coarse hierarchy; only four matched subject/input/result triples pass the initial ascending-domain compatibility rule. This is an intentionally adverse fixture, not a measured retrieval efficiency result. The descending case can be supported in a later version with a consistently reversed comparator; the current fixture explicitly excludes it.

| Candidate | Structural result | Domain gate |
|---|---|---|
| Integer / Integer / Integer | PASS (imitation) | PASS |
| Float / Float / Float | PASS | PASS |
| String / String / String | PASS | PASS |
| Timestamp / Timestamp / Timestamp | PASS | PASS |
| Integer / String / Integer | PASS | FAIL: capability mismatch |
| Integer / DescendingInteger / Integer | PASS | FAIL: order contract |
| HashLookup / Integer / Integer | PASS | FAIL: unsupported capability |
| Integer / Unsorted / Integer | FAIL if mapped outside sibling branch | Not scheduled |

The structural stage is distinguished from the complete SPEC-003 admission decision, which also applies declared task constraints. The rejected joint tuples are diagnostic records, not admitted formal proposals.

## 7. Execution plugin and independent oracle

The plugin binds a target profile to a comparator and input validator. It checks the domain and sortedness, runs the proposed implementation and compares the result against a linear scan. The oracle does not use binary search or its partition logic. Both use the frozen comparison contract; this shared dependency can conceal comparator defects, so domain-specific expected-result fixtures are also required.

The search core uses O(log n) comparisons and O(1) auxiliary space assuming constant-time comparison and random access. The illustrative preflight checks sortedness in O(n), and the oracle is O(n); neither is included in the core complexity claim. String comparison cost depends on key length. No wall-clock advantage is claimed.

## 8. Frozen validation plan

Before executing, declare the operation, target profile, comparator version, input domain, expected results, implementation version, oracle version and case budget. The reference fixture uses 12 valid cases and three invalid cases. All cases must be accounted for. Invalid input rejection is a distinct contract test, not evidence of a successful search on that input.

| Profile | Input | Query | Expected |
|---|---|---|---:|
| Integer | [] | 1 | -1 |
| Integer | [1] | 1 | 0 |
| Integer | [1,2,2,4] | 2 | 1 |
| Integer | [1,2,4] | 3 | -1 |
| Integer | [1,2,4] | 0 | -1 |
| Integer | [1,2,4] | 5 | -1 |
| Float | [-1.5,0.0,0.0,2.5] | 0.0 | 1 |
| Float | [0.1,0.5] | 0.2 | -1 |
| String | [ant,bee,bee,cat] | bee | 1 |
| String | [ant,cat] | dog | -1 |
| Timestamp | [10,20,20,30] | 20 | 1 |
| Timestamp | [10,20,30] | 25 | -1 |

Timestamp keys are integer UTC epoch seconds in this fixture; timezone parsing and conversion are explicitly excluded. Strings use Python's case-sensitive lexicographic ordering, not locale collation. Floats are finite IEEE-style Python floats; approximate equality is excluded.

## 9. Runnable reference fixture

Save the following block as `ex002.py` and run `python ex002.py` with Python 3. No external dependencies are needed. The code demonstrates the laboratory, not the full IBMT runtime.

```python
from itertools import product
from math import isfinite

profiles = ('Integer', 'Float', 'String', 'Timestamp')
subjects = profiles + ('HashLookup',)
inputs = profiles + ('DescendingInteger',)
raw = list(product(subjects, inputs, profiles))
# Every node in each finite domain is Same or immediate Sibling.
structural = raw[:]
admitted = [t for t in structural if t[0] == t[1] == t[2]]
assert (len(raw), len(structural), len(admitted)) == (100, 100, 4)


def cmp(a, b):
    return (a > b) - (a < b)


def preflight(profile, xs, q):
    def valid(x):
        if profile in ('Integer', 'Timestamp'):
            return type(x) is int
        if profile == 'Float':
            return type(x) is float and isfinite(x)
        if profile == 'String':
            return type(x) is str
        return False
    if not all(valid(x) for x in [*xs, q]):
        raise ValueError('key domain')
    if any(cmp(a, b) > 0 for a, b in zip(xs, xs[1:])):
        raise ValueError('ordering')


def binary(xs, q):
    lo, hi = 0, len(xs)
    while lo < hi:
        mid = (lo + hi) // 2
        if cmp(xs[mid], q) < 0:
            lo = mid + 1
        else:
            hi = mid
    return lo if lo < len(xs) and cmp(xs[lo], q) == 0 else -1


def oracle(xs, q):
    return next((i for i, x in enumerate(xs) if cmp(x, q) == 0), -1)


cases = [
    ('Integer', [], 1, -1),
    ('Integer', [1], 1, 0),
    ('Integer', [1, 2, 2, 4], 2, 1),
    ('Integer', [1, 2, 4], 3, -1),
    ('Integer', [1, 2, 4], 0, -1),
    ('Integer', [1, 2, 4], 5, -1),
    ('Float', [-1.5, 0.0, 0.0, 2.5], 0.0, 1),
    ('Float', [0.1, 0.5], 0.2, -1),
    ('String', ['ant', 'bee', 'bee', 'cat'], 'bee', 1),
    ('String', ['ant', 'cat'], 'dog', -1),
    ('Timestamp', [10, 20, 20, 30], 20, 1),
    ('Timestamp', [10, 20, 30], 25, -1),
]
for p, xs, q, expected in cases:
    preflight(p, xs, q)
    assert binary(xs, q) == oracle(xs, q) == expected

invalid = [
    ('Integer', [3, 1, 2], 1),
    ('Float', [0.0, float('nan')], 0.0),
    ('Integer', [1, '2'], 1),
]
for p, xs, q in invalid:
    try:
        preflight(p, xs, q)
    except ValueError:
        pass
    else:
        raise AssertionError('invalid input accepted')

# Deliberately defective arbitrary-match implementation.
def mutant(xs, q):
    lo, hi = 0, len(xs) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        c = cmp(xs[mid], q)
        if c == 0:
            return mid
        if c < 0:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1

xs, q = [1, 2, 2, 2, 4], 2
assert mutant(xs, q) == 2 and oracle(xs, q) == 1
print('100 raw; 100 structural; 4 joint-admitted')
print('12 valid cases passed; 3 invalid cases rejected')
print('Arbitrary-match mutant falsified: expected 1, observed 2')
```

## 10. Why the implementation works

The lower-bound loop maintains the invariant that every index below lo has key strictly below the query, and every index at or above hi has key not below the query. Sortedness and comparator consistency justify discarding half of the remaining interval. The interval shrinks until lo equals hi. The final comparison distinguishes the first equivalent key from an insertion point. This argument is conditional on the operation preconditions; the finite fixture alone does not prove those preconditions for arbitrary comparators.

## 11. Falsification and evidence

The arbitrary-match mutant returns index 2 on `[1,2,2,2,4]` with query 2. The independent oracle returns index 1. This falsifies the mutant's first-match claim, not binary search as a method family. Archive the exact input, query, expected and observed values, implementation identity, comparator and scope. In a production run use SPEC-005 evidence envelopes and immutable references.

| Observation | Residual | Next probe |
|---|---|---|
| Duplicate returns later index | E-IMPL | Compare lower-bound and arbitrary-match variants |
| Unsorted input | E-SCOPE | Verify input contract and preflight |
| NaN | E-COMPAT | Test comparator domain and equivalence laws |
| Mixed incomparable keys | E-COMPAT | Check domain typing or explicit normalization |
| Oracle unavailable | E-ORACLE | Restore independent reference; do not falsify |
| Timeout | E-RESOURCE | Determine whether a declared resource claim was violated |

## 12. From residual to candidate CCC and MDT

A candidate CCC coordinates subject capability, input ordering, comparator semantics and result semantics. It is a joint predicate, not merely three independent tree relations. A candidate MDT adds method-relevant perspectives for random access, ordering direction, comparator equivalence and duplicate policy. Keep native method records unchanged. Version the organizational snapshot and test new constraints against positive and negative cases before publication.

A reusable operator hypothesis is: preserve the partition invariant and result contract while replacing the key domain and binding a compatible comparator. Preconditions include finite stable random access, consistent ordering and equivalence. Its output is a proposal, not a validated method. A manually supplied operator illustrates the intended structure; it does not demonstrate automatic operator discovery.

## 13. Distinguishing reuse from method learning

The same Python implementation works across the four profiles. If a generic implementation and its full domain contract were already available, instantiating it is ordinary reuse. If a target binding was absent and the system independently proposed and validated it, record a newly validated applicability claim, not a newly invented algorithm. Stronger evidence of method intelligence requires a learned operator to improve discovery on held-out tasks beyond generic reuse and library expansion.

## 14. Comparative experiment design

Freeze task splits, available source knowledge, operation and validation budgets before comparing exact imitation, pure SI, independent LLM, SI plus LLM evaluator, independent fusion, bounded substitution and generic-program reuse. Give all arms equivalent access to the declared source contract. Record candidate coverage, unique validated target bindings, rejected tuples, oracle calls, generation cost and maintenance cost. Distinguish generation from evaluation budgets. Preserve LLM provenance and avoid exposing SI candidates before independent generation. No LLM calls are required for this reference fixture.

For a stronger experiment, train or construct the operator on integer and string tasks, then freeze it and evaluate on unseen ordered record keys and custom comparator tasks. Include a baseline with the same expanded method library but no new operator. Do not tune on the held-out cases. Report failures and inconclusive runs as well as successes.

## 15. Conformance checklist

| ID | Required behavior |
|---|---|
| C01 | Fixed operation identity |
| C02 | Same distinguished from Sibling |
| C03 | Descendant direction preserved |
| C04 | Missing mapping unresolved |
| C05 | No transitive closure of relation union |
| C06 | Bounded deterministic enumeration |
| C07 | Joint constraint gate separate from hierarchy |
| C08 | Empty input returns -1 |
| C09 | Duplicates return first index |
| C10 | Absent key returns -1 |
| C11 | Invalid ordering rejected |
| C12 | NaN rejected |
| C13 | Mixed domain rejected |
| C14 | Independent oracle detects mutant |
| C15 | Evidence scope retained |
| C16 | Distinct implementation variants preserved |
| C17 | Budget exhaustion not ordinary failure |
| C18 | Structural update requires qualification |

The fixture covers selected checks only. Full schema, tree traversal, provenance, budget and publication tests remain implementation work.

## 16. Explicit leftovers and relay invitation

Explore comparator synthesis, locale-sensitive collation, descending order, stable record keys, floating-point exceptional values, and non-random-access data structures. Each changes a specific assumption; do not silently broaden the operation. Test whether learned compatibility constraints improve held-out discovery enough to justify their maintenance cost. Preserve counterexamples even when the associated candidate is rejected.

The next laboratory, [EX-003](EX-003-AI-Coding-and-Executable-Method-Learning-Lab.md), extends this digital closure to implementation generation and code governance.

## 17. Conclusion

Binary search supplies a small, inspectable digital world in which structural transfer, joint compatibility, implementation, oracle validation and falsification can be separated. The long-term question is not whether binary search works on another ordered type, but whether validated transfer experience can become a reusable operator that makes future method discovery more effective. That question remains open.
