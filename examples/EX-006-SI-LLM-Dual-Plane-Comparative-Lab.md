# EX-006 — SI–LLM Dual-Plane Comparative Lab

**Project:** Imitation-Based Method Transfer (IBMT), Research Project No. 100  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Initiated:** 2026-11-26  
**License:** Apache-2.0  
**Status:** Executable synthetic replay fixture; live comparative experiment proposed, not performed.

## 1. Research objective

The preceding examples establish small, domain-specific transfer and validation loops. This example asks whether two heterogeneous discovery mechanisms can improve the discovery of useful methods under explicit resource constraints. SI uses explicit hierarchical organization; an LLM may exploit implicit method knowledge and contextual relationships not yet represented in that organization.

The central hypothesis is complementarity, not universal superiority. A second generator may discover useful candidates, duplicate existing discoveries, introduce errors, or consume resources better spent on validation. All four outcomes matter.

This lab operationalizes [IBMT-006](../papers/IBMT-006-Heterogeneous-SI-LLM-Dual-Plane-Method-Transfer.md) and [SPEC-004](../specs/SPEC-004-SI-LLM-Dual-Plane-and-Candidate-Fusion.md). It separates an executable synthetic replay, which tests bookkeeping and scheduling, from a future live experiment, which tests the research hypothesis.

## 2. Architectural contract

![Dual-plane method transfer](../figures/Fig-006-SI-LLM-Dual-Plane-Method-Transfer.png)

```mermaid
flowchart TD
 T[Common frozen task] --> S[SI generator]
 T --> L[Independent LLM generator]
 S --> C[Commit SI output]
 L --> D[Commit LLM output]
 C --> F[Canonical admission and fusion]
 D --> F
 F --> E[Optional contextual evaluator]
 F --> V[Independent validation]
 E --> V
 V --> R[Evidence and residual ledger]
 R --> Q[Separate structural qualification]
```

Generation, contextual evaluation, and validation are distinct roles. The independent LLM generator cannot inspect current SI results before committing. The SI generator cannot inspect current LLM results. The evaluator can inspect committed candidates but cannot retrospectively change either generation record. The validator does not use agreement as an oracle. Structural changes belong to a subsequent snapshot.

Procedural isolation is not statistical independence. Shared examples, training data, task framing and implementation dependencies can produce correlated errors.

## 3. Common task: stable identity deduplication

Reuse the digital setting of [EX-003](EX-003-AI-Coding-and-Executable-Method-Learning-Lab.md). The operation is `StableFirstByIdentity@1`: return the first complete record for each identity, preserving encounter order. Identity is defined by the task, not by the generator. The source is an integer deduplication method; the target is structured records with `id`, `site`, and `payload` fields. In this fixture identity is the pair `(id, site)`, with exact string equality.

The Subject-SOS tuple describes the executing algorithm capability, input representation, fixed operation, and output contract. The target task pins all four references. Alternative implementations are variants of that tuple, not distinct semantic methods. This deliberate choice tests the distinction between semantic fusion and implementation fusion.

For the replay, the finite implementation catalog below stands in for separately versioned implementation artifacts. It is not a full SPEC-001 registry or SPEC-003 candidate-domain enumeration. A live run must resolve actual canonical references and preserve the kernel's source-path witnesses.

| Variant | Implementation strategy | Expected behavior (fixture author only) |
|---|---|---|
| scan | Linear scan of previously retained records | Correct |
| pair | Hash set of composite identity tuples | Correct |
| nested | Dictionary of sets indexed by id | Correct |
| id_only | Ignore site | Incorrect |
| whole | Compare entire records | Incorrect |
| sorted | Sort retained records by identity | Incorrect |

The last column is withheld from live generators and evaluators. The fixture catalog intentionally contains known defects; its results cannot estimate real-world discovery rates.

## 4. Six experimental arms

| Arm | Discovery and scheduling policy |
|---|---|
| A | Exact imitation: source equality strategy without representation adaptation |
| B | Pure SI hierarchical transfer, with deterministic scheduling |
| C | Independent LLM generation, with deterministic scheduling |
| D | Same SI output as B, reordered by a contextual evaluator |
| E | Independent SI and LLM output, exact fusion and round-robin scheduling |
| F | Bounded unconstrained substitution within the common hard task contract |

Arm F relaxes hierarchical admission, not operation, scope, safety, or semantic constraints. Arm D cannot add candidates: otherwise the evaluator's scheduling contribution is confounded with discovery. A later evaluator-plus-generator arm may be registered separately.

For live experiments, exact imitation may produce no admissible target candidate. Do not manufacture one. The replay models A as the naive whole-record equality adaptation, explicitly a baseline surrogate rather than a SPEC-003 exact-imitation witness. This limitation must accompany all replay results.

## 5. Two levels of candidate identity

Let K be the canonical semantic key from SPEC-003, including domain, four resolved references, context and applicable contract revision. Let V be a separately pinned implementation variant identity. Fusion first groups by K, then preserves variants and provenance within each group. Two proposals sharing K do not necessarily share V. Two implementations with equivalent observed outputs are not automatically the same V.

In this fixture every variant has the same K. Consequently semantic intersection is one key, while variant intersection may contain multiple artifacts. Report both levels; never inflate method discovery counts by counting implementations as distinct methods.

For committed variant sets S and L, calculate intersection, both directional differences, and union. Record the originating plane and original proposal reference for every variant. A duplicate is validated once only when implementation identity, claim, context and frozen validation plan are identical. Otherwise it receives a separate validation record.

## 6. Admission and isolation

A live LLM adapter receives the same fixed operation, finite semantic domains and hard task constraints as SI. It may propose a candidate outside the SI hierarchy if it remains within those shared constraints. Unresolved references enter a diagnostic queue; known hard-constraint violations are rejected. Neither outcome is silently converted into a valid proposal. SI kernel decisions remain immutable.

Freeze task, source library, registry, tree snapshot, operation contract, common evidence, generator-specific evidence, prompt, model identifier, tool permissions and budgets. Commit both independent outputs before contextual evaluation. Record exposure history and actual artifacts. A replay consumes recorded outputs; it does not reproduce model generation.

The synthetic replay below uses authored lists as stand-ins for committed plane outputs. No LLM is called and no real SI hierarchy is searched. The labels SI and LLM denote fixture channels only.

## 7. Validation plan

Use the same deterministic finite suite for every arm. The record alphabet contains two records sharing identity but differing payload, one sharing id but differing site, and one with another id. Enumerate every sequence of length zero through four. The independent oracle computes first occurrence by examining the original prefix, rather than using the candidate's hash or retained-list structure.

Freeze the suite and expected contract before scheduling. A variant is `VALIDATED` only for this finite suite if all cases agree; a mismatch yields `FALSIFIED` with the first counterexample. An unselected variant is `NOT_TESTED`. Runtime or oracle failures would yield `INCONCLUSIVE`, not a method falsification. The small reference program assumes well-formed records and does not test malformed input or sandbox isolation.

A live implementation must follow [SPEC-005](../specs/SPEC-005-Execution-Validation-and-Evidence-Contract.md), including isolated execution, evidence artifacts, resource limits and independent oracle qualification. Do not execute arbitrary model-generated code in an unrestricted process.

## 8. Executable replay fixture

Save the following block as `ex006.py` and run with Python 3. No third-party packages are required. The budget is three distinct variant validations per arm. All variants have equal fixture cost; this is not a claim of equal real computational cost.

```python
from itertools import product
from collections import defaultdict

ALPHABET = [('a','x','p'), ('a','x','q'),
            ('a','y','r'), ('b','x','s')]
CASES = [list(xs) for n in range(5)
         for xs in product(ALPHABET, repeat=n)]

def key(r):
    return r[:2]

def oracle(xs):
    return [r for i,r in enumerate(xs)
            if all(key(r) != key(p) for p in xs[:i])]

def run(name, xs):
    out, seen, nested = [], set(), defaultdict(set)
    for r in xs:
        if name == 'scan':
            keep = not any(key(r) == key(p) for p in out)
        elif name in ('pair', 'sorted'):
            keep = key(r) not in seen
            seen.add(key(r))
        elif name == 'nested':
            keep = r[1] not in nested[r[0]]
            nested[r[0]].add(r[1])
        elif name == 'id_only':
            keep = r[0] not in seen
            seen.add(r[0])
        elif name == 'whole':
            keep = r not in out
        else:
            raise ValueError(name)
        if keep:
            out.append(r)
    return sorted(out, key=key) if name == 'sorted' else out

# Authored replay inputs, NOT live generator outputs.
S = ['scan', 'id_only', 'pair']
L = ['nested', 'whole', 'pair', 'sorted']

def round_robin(a, b):
    result = []
    for i in range(max(len(a), len(b))):
        for seq in (a,b):
            if i < len(seq) and seq[i] not in result:
                result.append(seq[i])
    return result

provenance = defaultdict(set)
for plane, seq in [('SI', S), ('LLM', L)]:
    for v in seq:
        provenance[v].add(plane)

arms = {
    'A': ['whole'],
    'B': S,
    'C': L,
    'D': ['scan', 'pair', 'id_only'],
    'E': round_robin(S,L),
    'F': ['sorted', 'id_only', 'nested', 'scan', 'pair', 'whole'],
}

def validate(v):
    for i,xs in enumerate(CASES, 1):
        expected, actual = oracle(xs), run(v,xs)
        if expected != actual:
            return ('FALSIFIED', i, (xs, expected, actual))
    return ('VALIDATED', len(CASES), None)

BUDGET = 3
summary = {}
for arm, queue in arms.items():
    selected = queue[:BUDGET]
    records = {v: validate(v) for v in selected}
    good = sum(r[0] == 'VALIDATED' for r in records.values())
    bad = sum(r[0] == 'FALSIFIED' for r in records.values())
    summary[arm] = (len(queue), good, bad, len(queue)-len(selected))
    print(arm, summary[arm], 'case checks:',
          sum(r[1] for r in records.values()))

assert len(CASES) == 341
assert set(S) & set(L) == {'pair'}
assert set(S) - set(L) == {'scan','id_only'}
assert set(L) - set(S) == {'nested','whole','sorted'}
assert len(provenance) == 6
assert provenance['pair'] == {'SI','LLM'}
assert arms['E'] == ['scan','nested','id_only','whole','pair','sorted']
assert set(arms['D']) == set(arms['B'])
assert summary == {'A':(1,0,1,0), 'B':(3,2,1,0),
                   'C':(4,2,1,1), 'D':(3,2,1,0),
                   'E':(6,2,1,3), 'F':(6,1,2,3)}
for v in ('scan','pair','nested'):
    assert validate(v)[0] == 'VALIDATED'
for v in ('id_only','whole','sorted'):
    assert validate(v)[0] == 'FALSIFIED'
print('All replay assertions passed.')
```

## 9. Interpretation of replay results

| Arm | Proposed variants | Validated | Falsified | Not tested |
|---|---:|---:|---:|---:|
| A | 1 | 0 | 1 | 0 |
| B | 3 | 2 | 1 | 0 |
| C | 4 | 2 | 1 | 1 |
| D | 3 | 2 | 1 | 0 |
| E | 6 | 2 | 1 | 3 |
| F | 6 | 1 | 2 | 3 |

The union expands variant coverage from three or four to six. Under the three-variant budget, fusion does not improve the number validated over either individual plane. It does discover a different validated portfolio: scan and nested rather than scan and pair or nested and pair. With sufficient budget all three correct variants can be found. That is a property of the authored fixture, not evidence of real LLM complementarity.

Arm D changes order but not final counts at this budget. At budget two it would validate two variants while B validates one. This illustrates why budget curves and time-to-first-success are more informative than a single endpoint. A consumes fewer slots because its queue is exhausted; report unused budget rather than padding it with artificial work.

All successful variants implement the same semantic method. The validated semantic-key count is therefore at most one per arm. No new semantic method or autonomous learning capability is established by this replay.

## 10. Residual localization

| Observation | Possible explanation | Next discriminating probe |
|---|---|---|
| SI-only scan | Explicit source reuse | Test under larger input and compare cost |
| LLM-only nested | Missing organizational strategy or different search order | Add a declared representation perspective in a new snapshot |
| Shared pair | Common source knowledge | Independent execution; inspect shared dependencies |
| id_only counterexample | Incomplete identity projection | Vary site while holding id fixed |
| whole counterexample | Representation equality confused with task identity | Vary payload while holding identity fixed |
| sorted counterexample | Output-order obligation lost | Reverse the encounter order of distinct identities |
| Untested pair in E | Scheduling budget | Replay with larger budget or preregistered alternative scheduler |

A difference is an observation, not an established cause. In particular an LLM-only candidate is not proof that the SI hierarchy is deficient. Check coverage, truncation, common inputs and source policy first. Preserve the original results and link each probe to its motivating residual.

## 11. Live experiment protocol

Construct a task family spanning EX-002 binary search, EX-003 object identity and EX-004 finite Horn reasoning. Use a development split for hierarchy design and prompt tuning, and a held-out split for final comparison. Freeze task contracts and oracle suites before generation. Include negative controls where no transfer is valid and tasks where a generic library function already solves the problem.

For each task, run B and C independently, commit both, then derive E from the committed results. Derive D from the same B output using a separate evaluator session. This paired design isolates scheduling from generation. Run A and F against the same task. Repeat stochastic generation using a preregistered number of trials and report model version, settings, failures and unavailable metadata. Do not select only successful runs.

The live LLM prompt should request complete Subject-SOS bindings using allowed references, source method references when known, implementation proposal, assumptions, unresolved constraints and suggested tests. It must forbid changing the operation and claiming validation. The evaluator prompt instead requests contextual factors, missing evidence and test priority, without adding candidates or issuing validation verdicts. Record actual prompts and outputs, not merely templates.

Use an independent oracle author or separately reviewed reference implementation. Keep held-out cases inaccessible to generators. A model's self-assessment is not an independent oracle. Record any contamination or shared implementation dependency.

## 12. Resource accounting and metrics

Equal validation slots alone do not imply equal cost. Record SI work units, index setup and maintenance, LLM input/output tokens, calls, latency, monetary cost where available, fusion work, execution time and oracle cost. Report both a fixed validation-budget comparison and a fixed total-resource comparison with a declared cost model. Include the cost of both generators in E; paired reuse for experimental convenience must not be mistaken for free production generation.

Report per task and across tasks: admitted semantic keys and variants, validated distinct keys and variants, unique validated contributions per plane, intersection size, falsification and inconclusive counts, untested coverage, time and cost to first validated method, and validation yield per resource unit. For precision among tested candidates use validated / (validated + falsified), separately reporting inconclusive and untested counts. Do not call this population precision when scheduling is selective. Recall requires a known exhaustive reference set; otherwise report discovered coverage only.

Compare paired task-level differences with uncertainty intervals appropriate to the sample design. Report raw counts, failures and budget curves. Do not treat variants or individual test cases from one task as independent research samples. Predefine success thresholds and stopping rules before the live run.

## 13. Structural relay and operator growth

Export evidence-backed episodes to [SPEC-006](../specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md). The identity counterexamples motivate a candidate CCC connecting identity projection, representation and output obligations. An on-demand perspective can organize implementation strategies by equality, hashing and order preservation. Repeated validated usefulness may justify persistent organization, but one fixture cannot establish that value.

A candidate `IdentityProjectionLift@1` from EX-003 may be evaluated in a separate experiment: compare unchanged library, expanded library, and the same expanded library plus the qualified operator on unseen tasks. Preserve equal access to methods and validation budgets. Measure incremental discovery, costs and regressions. An operator that merely wraps an existing generic function is not evidence of growing method intelligence.

## 14. Conformance checklist

| ID | Requirement | Replay coverage |
|---|---|---|
| C01 | Fixed operation | Fixture contract only |
| C02 | Pinned semantic key | Conceptual, one key |
| C03 | Complete reference resolution | Pending |
| C04 | Independent generation exposure log | Pending |
| C05 | Immutable SI decisions | Pending runtime |
| C06 | Separate evaluator role | Authored ordering only |
| C07 | Evaluator preserves candidate set | Asserted |
| C08 | Exact variant deduplication | Asserted |
| C09 | Preserve both origins | Asserted |
| C10 | Intersection and directional differences | Asserted |
| C11 | Deterministic round-robin | Asserted |
| C12 | Validation budget | Asserted through counts |
| C13 | Independent finite oracle | Executed |
| C14 | Counterexample detection | Executed |
| C15 | Untested is not falsified | Asserted through counts |
| C16 | Runtime failure classification | Pending |
| C17 | Evidence envelope integration | Pending |
| C18 | Versioned residual relay and held-out qualification | Pending |

## 15. Explicit leftovers and research boundary

The replay is a small executable illustration of set fusion, provenance, scheduling and finite validation. It does not implement the complete SPEC-003 kernel, SPEC-004 exchange schema, SPEC-005 evidence envelope or SPEC-006 relay runtime. It does not test real LLM behavior, actual hierarchical discovery, autonomous perspective creation or empirical superiority. The authored candidate lists and evaluator order are deliberately constructed. The fixture's variant-level catalog is not a substitute for semantic candidate generation. A live comparison must include multiple distinct semantic keys, multiple source methods, genuine SI relation witnesses and independent LLM outputs.

The next engineering milestone is a small end-to-end implementation with a frozen task registry, independent generation adapters, bounded execution, machine-readable evidence and reproducible run manifests. Only then should claims about complementarity be evaluated.

## 16. Closing principle

> Preserve heterogeneous discovery, fuse without erasing provenance, validate without trusting agreement, and learn only from qualified differences.

The goal is not to make SI and LLM agree more often. It is to discover more useful methods, understand why their discovery mechanisms differ, and determine whether validated differences can improve future method learning.
