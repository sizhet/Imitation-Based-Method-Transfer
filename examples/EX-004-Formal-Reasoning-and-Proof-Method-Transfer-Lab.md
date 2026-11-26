# EX-004 --- Formal Reasoning and Proof Method Transfer Lab

**Project:** IBMT --- Imitation-Based Method Transfer\
**Authors:** Sizhe Tan & GPT-Obot\
**Version:** 0.1.0\
**Research Project:** No. 100\
**Status:** Executable reference micro-lab; autonomous discovery and runtime conformance pending\
**License:** Apache-2.0

## 1. Purpose

Formal reasoning is a promising digital-first environment because proof obligations, inference rules and countermodels can be made explicit. This laboratory transfers an implication-chain method from propositional reasoning to a finite, function-free, unary Horn-rule fragment. It investigates how a method can preserve its inference semantics while changing the representation of the objects on which it operates.

The objective is not to invent modus ponens or forward chaining. Both are established techniques. The research question is whether IBMT can discover, validate and subsequently reuse a transfer rule that adapts a known method to a new representation. The present authored fixture demonstrates the local execution and validation loop, not autonomous discovery.

## 2. Dependencies and scope

The laboratory follows [IBMT-005](../papers/IBMT-005-Hierarchical-Method-Transfer-MVP-Algorithm.md), [IBMT-007](../papers/IBMT-007-Growing-Transfer-Intelligence-CCC-and-MDT.md) and [IBMT-009](../papers/IBMT-009-Digital-First-Method-Learning-Hypothesis.md). Its interfaces correspond to [SPEC-001](../specs/SPEC-001-Subject-SOS-Method-Schema.md), [SPEC-002](../specs/SPEC-002-Method-Cluster-and-Differential-Tree-Schema.md), [SPEC-003](../specs/SPEC-003-Hierarchical-Transfer-Kernel.md), [SPEC-004](../specs/SPEC-004-SI-LLM-Dual-Plane-and-Candidate-Fusion.md), [SPEC-005](../specs/SPEC-005-Execution-Validation-and-Evidence-Contract.md) and [SPEC-006](../specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md).

The examples are compact logical fixtures, not serialized SPEC envelopes. Classical two-valued semantics, a nonempty explicitly enumerated domain, distinct named individuals, positive facts and universally quantified definite rules are assumed. There are no function symbols, existential heads, negation, equality axioms or unrestricted first-order proof search. A negative entailment result is not a proof of the negated goal.

## 3. Source method: implication chaining

Given facts P and rules P -\> Q and Q -\> R, derive Q and then R. A proof certificate records each rule application and its premises. The general source operation is declared from the outset as `DeriveGroundHornGoal@1`: given a finite ground definite-rule theory and a ground goal, return a checked derivation or a bounded non-entailment result with a countermodel. The source uses only single-premise rules. A legacy operation restricted to propositional symbols would require an explicit contract revision before transfer.

``` text
M0 = (PropositionalForwardChainer, PropositionalHornTheory,
      DeriveGroundHornGoal@1, GroundGoalEvidence)
```

The operation preserves logical entailment, not surface similarity. It does not authorize affirming the consequent, reversing implications, assuming missing facts, or weakening proof obligations. The candidate engine may produce a trace; the domain plugin supplies independent checking and, in this finite lab, a countermodel when the goal is not entailed.

## 4. Target method and representation lift

Let D = {a,b}. Given P(a), and rules forall x: P(x) -\> Q(x), forall x: Q(x) -\> R(x), the target is R(a). Ground each universal rule for each member of D, then apply the source method. The target R(b) is not entailed by the same facts.

``` text
M1 = (FiniteUnaryRuleAdapter, FiniteUnaryHornTheory,
      DeriveGroundHornGoal@1, GroundGoalEvidence)
```

The adapter changes input representation but not the fixed ground inference contract. The plugin must verify that the grounding faithfully represents the declared finite-domain theory. The ground proof alone does not certify a faulty translation. Ground atoms are pairs (predicate, individual), not ambiguous concatenated strings.

## 5. Four differential trees

Use the following manually authored organization snapshot (all labels denote distinct pinned references in a full implementation).

  -----------------------------------------------------------------------------------------------------
  Role              Parent                       Source                        Target
  ----------------- ---------------------------- ----------------------------- ------------------------
  Subject           GroundHornReasoningAdapter   PropositionalForwardChainer   FiniteUnaryRuleAdapter

  StateA            GroundableFiniteHornTheory   PropositionalHornTheory       FiniteUnaryHornTheory

  Operation         LogicalDerivation            DeriveGroundHornGoal@1        same reference

  StateB            LogicalEvidence              GroundGoalEvidence            same reference
  -----------------------------------------------------------------------------------------------------

Subject and StateA are siblings; StateB is SAME. Operation is fixed. The three role witnesses pass under the declared perspective. These are method-relevant organizational assertions, not mathematical equivalence between propositional logic and first-order logic. The target's grounding obligation is a joint constraint. Unknown domain closure or unsupported syntax must yield unresolved or rejected preparation rather than a wildcard match.

## 6. Bounded transfer calculation

For a single source, choose the two subject references, two input theory references and one evidence reference. Four tuples pass the three hierarchical relations. Under the authored adapter contracts, only the matched propositional and finite-unary pairs pass joint compatibility; the cross-pairs fail. The result is one imitation and one nontrivial transfer proposal. This is a hand-calculated fixture, not a measured kernel run.

A formal proposal requires all hard gates to pass. If grounding cannot be established, record the unresolved diagnostic; do not claim formal admission. A subsequently discovered implementation bug does not retroactively invalidate the relation witness. The candidate key includes the context and pinned operation contract; different proof implementations retain separate variant identities.

## 7. TaskGraph to ActionGraph

The task graph has obligations: resolve theory and goal; establish finite-domain semantics; preserve the inference contract; produce evidence; adjudicate independently. The action graph implements these as parse/prepare -\> ground -\> derive -\> check trace -\> compare with independent finite-model oracle -\> archive. The checker and oracle receive the frozen theory, not a theory modified by the generator to make the goal true. Translation validation is a separate prerequisite.

The fixture directly constructs ground rules from trusted authored templates; it is not a parser for arbitrary formulas. A production adapter must reject unsupported variables, free variables, unknown individuals and invalid arities before execution.

## 8. Independent verification

Two complementary checks are used. A certificate checker replays rule applications, requiring the exact ground head and all ground premises to be available. An independent semantic oracle enumerates every Boolean valuation of the finite ground atoms, filters models satisfying facts and rules, and searches for a model where the goal is false. A countermodel refutes entailment, not necessarily the truth of the goal in the real world.

For six atoms there are 64 valuations. The positive definite fragment always has an all-true model. The oracle is exponential and deliberately small; it is a reference checker, not a proposed scalable reasoning engine. Forward chaining terminates because every successful step adds a previously absent atom from a finite vocabulary. Soundness follows by induction on trace length; completeness for this fragment follows because the saturated closure is itself a model and is contained in every model of the theory. These arguments do not extend automatically to unrestricted first-order logic.

## 9. Executable Python reference lab

Save the following block as `lab.py` and run with Python 3. No external dependencies. The finite atom universe is fixed by construction; the code is not a general input validator or a production proof checker. The generator and checker share ground rule data but not derivation state; the semantic oracle uses a different algorithm. Shared translation defects remain a risk.

``` python
from itertools import combinations, product

def ground(rules, domain):
    return [(tuple((p, x) for p in body), (head, x))
            for body, head in rules for x in domain]

def derive(facts, rules):
    known = set(facts)
    trace = []
    while True:
        before = len(known)
        for i, (body, head) in enumerate(rules):
            if head not in known and all(a in known for a in body):
                known.add(head)
                trace.append((i, head))
        if len(known) == before:
            return known, trace

def check(facts, rules, trace, goal):
    known = set(facts)
    for i, head in trace:
        if type(i) is not int or not 0 <= i < len(rules):
            return False
        body, expected = rules[i]
        if head != expected or not all(a in known for a in body):
            return False
        known.add(head)
    return goal in known

def oracle(atoms, facts, rules, goal):
    # Exhaustive finite-model entailment, independent of forward chaining.
    for bits in product((False, True), repeat=len(atoms)):
        model = {a for a, bit in zip(atoms, bits) if bit}
        if not set(facts) <= model:
            continue
        if any(set(body) <= model and head not in model for body, head in rules):
            continue
        if goal not in model:
            return False, model
    return True, None

D = ('a', 'b')
atoms = tuple(product(('P', 'Q', 'R'), D))
rules = ground([(('P',), 'Q'), (('Q',), 'R')], D)
facts = {('P', 'a')}
known, trace = derive(facts, rules)
assert check(facts, rules, trace, ('R', 'a'))
assert not check(facts, rules, trace, ('R', 'b'))
assert not check(facts, rules, [(0, ('Q', 'b'))], ('Q', 'b'))
assert not check({('Q', 'a')}, rules, [(0, ('P', 'a'))], ('P', 'a'))
assert not check(set(), rules, [(0, ('Q', 'a'))], ('Q', 'a'))
# Conjunctive premise: P(a) and Q(b) cannot jointly instantiate x.
conj = ground([(('P', 'Q'), 'R')], D)
assert not check({('P', 'a'), ('Q', 'b')}, conj, [(0, ('R', 'a'))], ('R', 'a'))
assert oracle(atoms, facts, rules, ('R', 'b'))[0] is False
count = 0
for bits in product((False, True), repeat=len(atoms)):
    fs = {a for a, bit in zip(atoms, bits) if bit}
    for rs in (rules, conj, rules + conj):
        closure, proof = derive(fs, rs)
        for goal in atoms:
            expected, countermodel = oracle(atoms, fs, rs, goal)
            assert (goal in closure) == expected
            if expected:
                assert check(fs, rs, proof, goal)
            else:
                assert countermodel is not None and goal not in countermodel
            count += 1
print(f'{count} entailment comparisons passed; four malformed proofs rejected')
```

## 10. Recorded results

The reference code was executed during document preparation. All assertions passed: 1,152 entailment comparisons (64 fact subsets × 3 rule sets × 6 goals), with proof replay for entailed goals and countermodel checks for non-entailed goals. Four deliberately malformed proof traces were rejected. The initial positive and negative goal checks also passed. These are exhaustive comparisons within the declared small fixture, not independent statistical samples or a benchmark of general proof intelligence.

The three rule sets are the two-rule chain, a conjunctive rule, and their union. The latter two exercise a generalization of the source's single-premise strategy within the predeclared definite-rule operation. The code uses full closure traces, not minimal proofs. It does not independently test arbitrary source-to-ground translations or execute a complete SPEC-003 kernel.

## 11. Counterexamples and localization

  --------------------------------------------------------------------------------------------------------------------
  Defect                   Witness                                                 Interpretation
  ------------------------ ------------------------------------------------------- -----------------------------------
  Variable binding drift   P(a) used to derive Q(b)                                Ground substitution not preserved

  Reversed implication     Q(a) used to derive P(a)                                Rule direction violated

  Missing premise          Q(a) derived from no facts                              Proof precondition violated

  Mixed witnesses          P(a), Q(b) used for R(a) under P(x) AND Q(x) -\> R(x)   Joint binding constraint violated
  --------------------------------------------------------------------------------------------------------------------

The last example is especially important: independent existence of matching predicates is insufficient. The same substitution must satisfy every occurrence of the shared variable. The rejected traces are implementation-level counterexamples. They do not falsify all possible implementations of the target method. An unsupported quantifier or unknown domain is instead a scope/preparation residual, not a logical counterexample. An exhausted model enumeration is inconclusive, not non-entailment.

## 12. Evidence and adjudication

For each run preserve the task and theory revisions, atom universe, grounding map, operation, source path, implementation variant, checker and oracle versions, resource budget, trace or countermodel, and adjudication scope. Under SPEC-005, a positive test can support VALIDATED only for the frozen finite test claim. A verified counterexample to a declared claim supports FALSIFIED for that variant and scope. An absent proof without a completed oracle is INCONCLUSIVE. A task not attempted is NOT_TESTED.

For example, the claim that the malformed binding-drift variant yields sound traces is falsified by its rejected Q(b) derivation. The corrected reference method passes the finite suite. The proof of soundness above is a separate mathematical argument, not a statistical inference from the suite. No full SPEC evidence envelope is emitted by this script.

## 13. Candidate CCC and MDT structures

A candidate CCC couples rule identity, substitution, premise availability, head identity and inference direction. Its positive constraint is that one consistent substitution satisfies every premise; its negative constraint rejects cross-individual witness mixing. A candidate MDT organizes residuals by predicate, variable binding, rule direction, quantifier/domain scope and proof obligation. These are proposed local organizational interfaces, not automatically learned structures.

The native proof records remain unchanged. A second organizational plane can index all episodes with binding failures, allowing a later method generator to retrieve them without traversing every proof. An on-demand perspective can examine quantifier scope when a new task requires it. Persistence requires repeated validated utility and held-out evaluation, not merely a plausible explanation.

## 14. Candidate transfer operator: FiniteGroundingLift@1

Input: a validated ground-rule method, a target finite-domain universal definite-rule theory, a ground goal and a declared grounding contract. Preconditions: finite nonempty domain, supported syntax, consistent variable binding, complete ground atom mapping, bounded grounding cost. Transformation: instantiate rules over the declared domain, preserve premise conjunction and direction, invoke the ground method, map evidence back to target rule instances. Output: a candidate method adapter, proof obligations, provenance and explicit unsupported cases.

The operator is not a theorem prover and does not authorize its own output. For k independent variables and domain size n, naive grounding may require n\^k instances per rule; the present unary fixture uses only one variable. Any budget limit must preserve the distinction between incomplete search and non-entailment. Qualification requires new tasks not used to construct the operator, regression checks and versioned publication under SPEC-006.

## 15. SI--LLM comparative extension

Pure SI retrieves the matched adapter using relation witnesses. An independent LLM may propose grounding, symbolic substitution or a different proof-search implementation under the same operation and task constraints. It must not see the current SI candidate set before submission. A separate contextual evaluator may later identify binding or scope risks. All candidates require canonical resolution, common hard admission and independent verification; an LLM-only candidate need not satisfy the SI hierarchy to enter the hybrid queue. Agreement is not proof.

Compare exact imitation, pure SI, independent LLM, SI plus evaluator, independent fusion and bounded unconstrained substitution. Also include an existing Horn engine with a standard grounding adapter as a strong domain baseline. Match resource and validation budgets, log incomplete coverage and separate generation cost from verification cost. No live LLM experiment has been performed.

## 16. From proof reuse to learning proof methods

Reusing a standard grounding adapter is ordinary method reuse. Discovering an unstored applicable adapter and validating it is a transfer episode. Extracting a reusable operator from multiple episodes is a candidate learning event. Demonstrating improved future discovery with that operator requires a held-out comparison against the same expanded method library without it. Suitable held-out tasks include new predicates, longer chains, cycles and conjunctive premises; multi-variable joins require an explicitly extended adapter and separate tests. Compare validated coverage, invalid proposals, verification cost and maintenance overhead. Do not count a renamed known technique as a novel logical method.

## 17. Conformance checklist and explicit leftovers

  ID    Requirement                               Status
  ----- ----------------------------------------- -------------------
  F01   Fixed operation and pinned task context   Authored fixture
  F02   Three relation witnesses                  Illustrative only
  F03   Cross-adapter mismatch rejected           Hand-calculated
  F04   Positive chain proof                      Executed
  F05   Unentailed goal distinguished             Executed
  F06   Binding drift rejected                    Executed
  F07   Reverse implication rejected              Executed
  F08   Missing premise rejected                  Executed
  F09   Mixed witnesses rejected                  Executed
  F10   Finite semantic oracle agreement          Executed
  F11   Proof replay on entailed goals            Executed
  F12   Unknown scope and unsupported syntax      Pending adapter
  F13   Budget exhaustion remains inconclusive    Pending runtime
  F14   Independent grounding validation          Pending
  F15   Evidence envelope and provenance          Pending
  F16   Independent SI--LLM generation            Pending
  F17   Held-out operator qualification           Pending
  F18   Atomic structural relay and rollback      Pending

The next engineering step is to wrap this micro-lab in the domain-plugin contract, freeze budgets and evidence envelopes, and validate the translation independently. Only then should the candidate operator be considered for qualification. See [SPEC-006](../specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md) and the planned [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md). The next example, [EX-005](EX-005-Robotic-Grasping-and-Action-Transfer.md), explores the additional execution and observation boundaries of embodied tasks.

> Preserve the inference contract, transfer the representation, verify the proof, and learn from the residual without confusing a valid proof with a learned proof method.
