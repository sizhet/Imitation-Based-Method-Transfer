# EX-003 — AI Coding and Executable Method Learning Lab

**Project:** IBMT — Imitation-Based Method Transfer  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** 0.1.0  
**Research Project:** No. 100  
**Status:** Executable reference micro-lab; autonomous learning and runtime conformance pending  
**License:** Apache-2.0

## 1. Purpose

AI Coding provides an unusually favorable environment for early method learning: programs are explicit artifacts, execution can be bounded, and many functional claims can be checked independently. This example investigates a small but consequential transition from code generation to method transfer and then to learning a rule for future method transfer.

The laboratory transfers a stable first-occurrence deduplication method from integer sequences to structured records. It exposes a residual that cannot be resolved by merely changing a type annotation: the identity of an object must be defined relative to the task. The resulting candidate operator separates identity projection from the traversal and retention strategy.

This is a digital-first experiment, not a claim that coding intelligence is equivalent to general intelligence. The source, trees, candidate implementations and tests are authored fixtures. No autonomous discovery or live LLM call is reported.

## 2. Research question and dependencies

Can an existing method be retrieved, transferred, implemented and independently validated under an explicit operation contract, and can the resulting evidence motivate a reusable transfer operator?

Read [IBMT-005](../papers/IBMT-005-Hierarchical-Method-Transfer-MVP-Algorithm.md), [IBMT-007](../papers/IBMT-007-Growing-Transfer-Intelligence-CCC-and-MDT.md) and [IBMT-009](../papers/IBMT-009-Digital-First-Method-Learning-Hypothesis.md). The laboratory follows the conceptual boundaries of [SPEC-001](../specs/SPEC-001-Subject-SOS-Method-Schema.md), [SPEC-002](../specs/SPEC-002-Method-Cluster-and-Differential-Tree-Schema.md), [SPEC-003](../specs/SPEC-003-Hierarchical-Transfer-Kernel.md), [SPEC-004](../specs/SPEC-004-SI-LLM-Dual-Plane-and-Candidate-Fusion.md), [SPEC-005](../specs/SPEC-005-Execution-Validation-and-Evidence-Contract.md) and [SPEC-006](../specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md). The compact fixtures below are not serialized SPEC envelopes.

## 3. Source method and fixed operation

A familiar integer deduplication program scans a sequence from left to right, remembers values already encountered, and retains only the first occurrence of each value. Its structural method is more general than its original implementation.

```text
M0 = (IntegerDeduplicator, IntegerSequence,
      StableFirstByIdentity@1, UniqueIntegerSequence)
```

The fixed operation takes a finite ordered sequence and a declared identity projection K. It returns the original elements whose identity has not appeared earlier, in original order. For every retained element at index i, there is no earlier index j with K(x[j]) = K(x[i]). Every identity present in the input has exactly one retained representative. No mutation of input is permitted.

For the source, K(x)=x. For target records, K(x) is a task-declared field or tuple of fields. The operation does not mean sorting, retaining the last occurrence, aggregating duplicate payloads, or choosing the most recent record. Those are different contracts. The source is interpreted under this parameterized contract from the outset; a legacy source with a narrower operation would require a separately governed contract migration, not silent fixed-operation transfer.

## 4. Target task and frozen constraints

The target task is to deduplicate a batch of event records by `event_id`, retaining the first complete record. Two records with the same identifier but different payloads are duplicates for this task. A missing identifier is outside the supported input domain and must be rejected by preparation.

```text
M1 = (RecordDeduplicator, EventRecordSequence,
      StableFirstByIdentity@1, UniqueEventRecordSequence)
```

The first MVP accepts ordinary Python integers (excluding bool) or records whose declared identity fields are strings. Identity keys must be immutable and hashable, and equality must be stable. The fixture uses finite in-memory sequences, no external I/O, and no concurrent mutation. It does not establish behavior for arbitrary Python objects or untrusted code.

## 5. Organizational plane and relation witnesses

The native method remains intact. An illustrative organizational snapshot contains the following four trees; all labels stand for revision-1 entities in a local fixture.

```text
Subject:    StableDeduplicator
            +-- IntegerDeduplicator
            +-- RecordDeduplicator
StateA:     OrderedSequence
            +-- IntegerSequence
            +-- EventRecordSequence
            +-- InventoryRecordSequence
Operation:  StableFirstByIdentity@1
StateB:     StableUniqueSequence
            +-- UniqueIntegerSequence
            +-- UniqueEventRecordSequence
            +-- UniqueInventoryRecordSequence
```

The source and target share immediate parents on S, A and B, and exactly the same operation. All edges are assumed applicable to this fixture. The three witnesses are Sibling, Sibling, Sibling; O is Same. No transitive closure of sibling relations is inferred. A full implementation must resolve versioned references, edge scopes and source eligibility under SPEC-002/003. Here the source is a reference fixture; its finite test evidence is established in the executable lab before it is used as a demonstration source, not as a certified repository member.

The structural result admits the target combination to further checks. It does not establish that an implementation exists, or that a record identity is correctly chosen. A known hard incompatibility at admission must reject the candidate; an implementation defect discovered later must not rewrite the original relation witnesses.

## 6. TaskGraph to ActionGraph

A minimal task graph contains: retrieve source; bind target identity; generate implementation variants; freeze validation plan; execute; compare; archive; localize; propose structural delta. Dependencies are explicit: execution requires preparation and a frozen plan, and publication requires independent qualification.

An action graph binds these tasks to concrete functions, artifact revisions and resource limits. In the reference script the bindings are local Python functions. In a future AI Coding adapter, an LLM can propose a patch, a dependency declaration and test suggestions. It must not modify the acceptance contract after seeing results. The adapter should execute generated artifacts only in an isolated environment with restricted filesystem/network access, time and memory limits. The supplied script is trusted illustrative code, not a sandbox for arbitrary generated programs.

## 7. Candidate variants and independent validation

| Variant | Transformation | Expected issue |
|---|---|---|
| V0 | Reuse integer set-based code on integers | Source baseline |
| V1 | Apply whole-object equality to records | Payload changes defeat identity deduplication |
| V2 | Store record dictionaries directly in a set | Unhashable object; implementation defect |
| V3 | Use declared identity projection before membership | Candidate repair |

All target variants share the same semantic target. Their implementation identities and evidence must remain distinct. V1 and V2 are intentionally defective fixtures, not outputs attributed to any LLM. V3 is a human-authored repair hypothesis.

The independent oracle uses a quadratic prefix comparison, not the candidate's hash-set algorithm. It returns complete first-occurrence records. The frozen suite checks equality with the oracle and input non-mutation. Invalid cases are checked at preparation and are not counted as successful functional tests. The oracle shares the declared identity projection because it is part of the task contract; incorrect task identity remains a possible common-mode specification error.

## 8. Executable reference laboratory

Save the following code as `ex003_lab.py` and run `python3 ex003_lab.py`. It requires only the Python standard library. Assertions must be enabled. All cases are small, deterministic and finite.

```python
from copy import deepcopy
from itertools import product


def stable_first(xs, key):
    seen, out = set(), []
    for x in xs:
        k = key(x)
        if k not in seen:
            seen.add(k)
            out.append(x)
    return out


def oracle(xs, key):
    return [x for i, x in enumerate(xs)
            if not any(key(y) == key(x) for y in xs[:i])]


def whole_object(xs, key):
    out = []
    for x in xs:
        if x not in out:
            out.append(x)
    return out


def raw_set(xs, key):
    return stable_first(xs, lambda x: x)


def prepare(xs, fields):
    if not fields:
        if any(type(x) is not int for x in xs):
            raise ValueError('integer domain required')
        return lambda x: x
    for x in xs:
        if not isinstance(x, dict) or any(
            f not in x or type(x[f]) is not str for f in fields
        ):
            raise ValueError('missing or invalid identity field')
    return lambda x: tuple(x[f] for f in fields)


def check(fn, xs, fields):
    key = prepare(xs, fields)
    before = deepcopy(xs)
    expected = oracle(xs, key)
    actual = fn(xs, key)
    return actual == expected and xs == before


source = [[], [1], [2, 1, 2], [3, 3, 3]]
assert all(check(stable_first, xs, ()) for xs in source)

r1 = {'event_id': 'A', 'payload': 'first'}
r2 = {'event_id': 'A', 'payload': 'later'}
r3 = {'event_id': 'B', 'payload': 'other'}
events = [[], [r1], [r1, r2], [r1, r3, r2],
          [r3, r3], [r2, r1, r3]]
fields = ('event_id',)
assert not check(whole_object, [r1, r2], fields)
try:
    check(raw_set, [r1], fields)
except TypeError:
    pass
else:
    raise AssertionError('expected unhashable record failure')
assert all(check(stable_first, xs, fields) for xs in events)

invalid = [[{'payload': 'missing'}], [{'event_id': 1}]]
for xs in invalid:
    try:
        prepare(xs, fields)
    except ValueError:
        pass
    else:
        raise AssertionError('invalid identity accepted')

# Exhaustive finite event domain: lengths 0..4 over three records.
count = 0
for n in range(5):
    for seq in product([r1, r2, r3], repeat=n):
        assert check(stable_first, list(seq), fields)
        count += 1
assert count == 121

# Illustrative reuse task, not a blinded held-out experiment.
a = {'sku': 'X', 'warehouse': 'A', 'qty': 1}
b = {'sku': 'X', 'warehouse': 'B', 'qty': 2}
c = {'sku': 'X', 'warehouse': 'A', 'qty': 3}
inv_fields = ('sku', 'warehouse')
assert check(stable_first, [a, b, c], inv_fields)
assert stable_first([a, b, c], prepare([a, b, c], inv_fields)) == [a, b]
assert not check(lambda xs, k: stable_first(xs, lambda x: x['sku']),
                 [a, b, c], inv_fields)
print('source=4; event=6; invalid=2; exhaustive=121; reuse=1')
print('counterexamples=3; all assertions passed')
```

## 9. Observations and evidence scope

The script was executed during document preparation. All assertions passed. Four source cases and six event cases agreed with the oracle; two invalid cases were rejected. The exhaustive finite event domain contains 1+3+9+27+81=121 sequences, including some already present in the six illustrative cases. These counts must not be added as independent statistical observations. One inventory reuse case passed. Three deliberately defective variants were exposed: whole-object equality, raw dictionary hashing and an incomplete composite key.

The finite claim is restricted to the exact fixture alphabet, lengths and declared identity semantics. It does not establish general correctness, performance or independent autonomous discovery. A raw-set TypeError is an implementation failure; under a frozen claim requiring successful execution on valid inputs it can refute that variant's totality, not the abstract method. The other two counterexamples are direct output mismatches. The source and repair share a generic implementation, so this lab demonstrates adaptation and validation, not invention of a new algorithm.

## 10. Residual localization

| Observation | Candidate localization | Probe |
|---|---|---|
| Same event ID, different payload retained twice | E-COMPAT / E-IMPL: identity semantics | Hold ID fixed, vary payload |
| Dictionary cannot enter set | E-IMPL: representation mismatch | Use immutable projected key |
| Same SKU at two warehouses collapsed | E-SCOPE / E-IMPL: incomplete identity projection | Hold SKU fixed, vary warehouse |
| Unknown identity field | E-PREP / E-SCOPE | Reject before execution |

These are scoped hypotheses supported by controlled fixture differences. A production residual must preserve exact variant, case, observation, oracle, contract and snapshot references. A candidate structural explanation is not a general causal conclusion. In particular, hashability alone does not establish correct identity.

## 11. Candidate CCC, MDT and transfer operator

A candidate CCC couples task identity, representation, equality, hashability, retention order and output semantics. An MDT could index residuals by identity arity, representation, comparator semantics and retention policy. These are proposed organizational views, not claims of a complete CCC or MDT implementation.

```text
Operator: IdentityProjectionLift@1 (candidate)
Input: validated source method; target identity contract; target representation
Guard: same StableFirstByIdentity@1 operation; stable equality;
       immutable hashable key; finite ordered sequence
Transform: bind identity projection K; retain traversal and first-occurrence rule
Output: executable-method proposal plus assumptions and source provenance
Reject/defer: missing identity, unstable equality, unsupported key representation
Validation: independent prefix oracle, boundary and counterexample suite
```

The operator does not infer the correct identity from field names. A task must declare it or a separate question-generation process must resolve it. The inventory example illustrates reuse with a composite key. It is not independent qualification because it was designed with the operator. A later blinded task set must compare the operator against generic-code reuse and direct AI Coding before publication.

## 12. SI–LLM dual-plane extension

Freeze a common task and operation contract. Run the SI proposal generator and an LLM generator without exposing either to the other's current candidates. Normalize exact semantic keys, preserve implementation variants, and apply the common hard-constraint gate. An LLM may propose a projection-based implementation even when a tree relation is missing; this enters the hybrid queue, not the pure SI result. After independent generation, an optional evaluator can suggest missing identity questions or discriminating probes. Neither agreement nor confidence is oracle evidence.

A future experiment compares exact imitation, pure SI, independent LLM, SI plus LLM evaluator, independent fusion and bounded unconstrained substitution. Add direct generic-library reuse as a coding-specific baseline. Freeze task sets, candidate and validation budgets, record token/runtime costs separately, and report unique validated targets and variants, failures, unresolved cases and maintenance costs. No such comparative run is claimed here.

## 13. Structural relay and growth experiment

Archive the source, target, relation witnesses, implementation variants, frozen plan, observations and localized residuals. Submit IdentityProjectionLift as a candidate structural delta under SPEC-006. Check conformance and regression on old tasks, then evaluate on previously unseen tasks selected without knowledge of the operator. Compare an unchanged library, an expanded method library, and the same expanded library plus qualified operators. A generic function already parameterized by key is a particularly strong baseline: if the operator adds no discovery or cost benefit, report that negative result. Only qualified deltas may be published in a new immutable snapshot with rollback support.

## 14. Conformance checklist and explicit leftovers

| Check | Status |
|---|---|
| Source finite suite; target finite suite; exhaustive fixture | Executed |
| Invalid identity rejection; non-mutation | Executed |
| Whole-object, raw-set and incomplete-key counterexamples | Executed |
| Composite identity reuse | Executed, illustrative only |
| Versioned registry and scoped relation witnesses | Pending runtime |
| SPEC-003 bounded search and admission | Pending runtime |
| SPEC-004 independent generation and fusion | Pending runtime |
| SPEC-005 serialized evidence and isolated execution | Pending runtime |
| SPEC-006 residual lifecycle and atomic relay | Pending runtime |
| Held-out operator qualification and cost comparison | Pending experiment |

Further work includes a versioned plugin, machine-readable fixtures, a sandboxed AI Coding adapter, explicit work budgets, and a pre-registered held-out evaluation. The reference script is not a full IBMT implementation.

## 15. Conclusion

The useful distinction is between generating a program that works, discovering where a method can be transferred, and learning a reusable mechanism that improves future discovery. AI Coding makes the first two unusually testable in a digital environment. The third remains an empirical research objective. A small, evidence-governed loop is preferable to a broad claim of autonomous method intelligence without a measurable baseline.

Next: [EX-004 — Formal Reasoning and Proof Method Transfer Lab](EX-004-Formal-Reasoning-and-Proof-Method-Transfer-Lab.md) (planned).
