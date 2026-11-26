# EXT-004 — Method Transfer Scoring and Decision Depth

**Project:** Imitation-Based Method Transfer (IBMT) · Research Project No. 100  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 · Exploratory Extension  
**License:** Apache-2.0  
**Status:** Research proposal with executable synthetic fixture; not a normative amendment.

## Abstract

The fixed-operation IBMT kernel determines structural admission, not the optimal allocation of discovery and validation resources. As method libraries, organizational planes and candidate populations grow, a learning system must decide which candidate to investigate, which uncertainty to resolve, and how far to pursue a branch. This extension proposes a separation between hard compatibility gates, evidence-conditioned confidence, task value, discovery value, resource cost and decision depth. It introduces a bounded action-selection policy that can allocate resources to validation, probing, deferral or termination without conflating priority with truth. A synthetic executable fixture illustrates the distinction between greedy validation and information-seeking probes. The long-term hypothesis is that validated decision policies can themselves become reusable method-learning operators.

## 1. Motivation and research boundary

A structurally admitted method is not necessarily correct, useful, cheap or worth testing immediately. Conversely, an unresolved candidate may be valuable because resolving its uncertainty could unlock an entire family of methods. A candidate with a high predicted success rate may merely repeat knowledge already available in the library.

IBMT therefore needs two distinct forms of intelligence:

- Transfer intelligence: generate and admit method proposals under explicit constraints.
- Decision intelligence: allocate limited resources among admissible proposals and unresolved questions.

The second must not silently change the first. SPEC-003 remains the fixed-operation admission kernel; SPEC-005 remains the execution and evidence contract; SPEC-006 remains the structural evolution and relay contract. This extension proposes a policy layer outside those interfaces.

The initial objective is not to construct a universal scoring formula. It is to expose the variables, decision boundaries and testable alternatives that make scoring useful and governable.

## 2. Five quantities that must remain distinct

| Quantity | Meaning | Prohibited interpretation |
|---|---|---|
| Structural relation | Witnessed relationship between source and target | Probability of success |
| Compatibility | PASS, FAIL or UNRESOLVED under the task contract | A soft preference that can be overridden by a score |
| Confidence | Estimated support for a specified claim | A validation verdict |
| Priority | Relative value of an available next action | Truth or universal method quality |
| Validation verdict | Evidence-based outcome under a frozen plan | Unrestricted generalization |

A FAIL cannot be rescued by a high priority. An UNRESOLVED candidate can receive a probe, but not unauthorized execution. A PASS authorizes consideration for validation, not necessarily physical execution. Independent authorization and safety constraints remain applicable.

Unknown confidence is not zero confidence. Missing evidence is not negative evidence. An untested proposal is not a falsified proposal.

## 3. Scoring as a perspective-dependent object

Let a method proposal be `M = (S, A, O, B)` with a pinned task context `T`. Define a decision record:

```text
DecisionView = {
  candidate_ref, task_ref, perspective_ref, evidence_snapshot,
  compatibility, confidence_estimate, confidence_basis,
  task_value, discovery_value, reuse_value,
  cost_estimate, uncertainty, risk_class,
  available_actions, policy_version
}
```

The record is not a new canonical method. It is a versioned organizational view of a method in a particular decision context. The same method can receive different priorities under different subjects, goals, budgets and evidence snapshots.

For example, a familiar implementation may be preferred in a production repair task, whereas a less familiar implementation with a novel applicability boundary may be preferred in a research experiment. Neither ranking establishes that one method is intrinsically superior.

## 4. Weak evidence and confidence governance

A confidence estimate must name the claim it concerns: for example, whether a particular implementation satisfies a frozen target contract on a declared input distribution. Confidence in semantic compatibility is not interchangeable with confidence in runtime performance or safety.

Evidence records should identify their source, scope, observation process, dependencies and contradictory observations. Repeated copies of the same LLM suggestion are not independent evidence. A hierarchy witness and a contextual LLM judgment may share the same underlying assumptions.

A simple first implementation may use ordinal confidence categories (unknown, weak, moderate, strong) rather than invented probabilities. Numerical probabilities should be used only when a defensible estimation procedure is available. Calibration can be evaluated on held-out tasks using reliability curves and Brier scores, with untested cases reported separately to expose selection bias.

A confidence update is not a validation event. Conflicting evidence creates an investigation obligation rather than an automatic average. A known counterexample to a universal contract cannot be canceled by many passing examples.

## 5. Action scoring rather than candidate scoring

For an eligible action `a` in decision state `x`, an illustrative utility is:

`U(a|x) = E[task gain] + λ E[discovery gain] + μ E[reuse gain] - κ E[cost]`.

All terms must be expressed in declared common utility units or normalized under a documented policy. The coefficients are policy parameters, not learned facts. Risk and authorization are hard gates before utility calculation; they are not penalties that can be outweighed by benefits.

Possible actions include retrieving a witness, asking a targeted question, testing an implementation, checking an oracle, probing a shared residual, refining a perspective, deferring a candidate and stopping a branch.

When cost estimates are uncertain, use conservative bounds or explicitly reserve resources. When gain estimates are unavailable, use a declared exploration policy or defer. Do not silently substitute zero for unknown quantities.

A simple ratio `expected gain / positive cost` is a useful greedy baseline, not a generally optimal policy. It ignores dependencies, setup costs, complementarity and the value of future options. Pareto comparison across cost, task value and discovery value is another useful baseline when scalar weights are not justified.

## 6. Decision depth is not tree depth

Decision depth describes the amount and kind of investigation committed to a question. It is not simply the number of edges traversed in a differential tree.

| Level | Illustrative action | Exit condition |
|---|---|---|
| D0 | Resolve identity and task scope | Invalid, unresolved or ready |
| D1 | Retrieve structural witnesses | Admission decision or missing witness |
| D2 | Probe joint compatibility | Known conflict or sufficient evidence |
| D3 | Run bounded independent validation | Scoped verdict or inconclusive |
| D4 | Localize counterexamples and test alternatives | Localized residual or deferred branch |
| D5 | Qualify a reusable operator or perspective | Held-out qualification and approval |

These levels are not mandatory sequential stages. A known failure may terminate at D1; an oracle defect may return a D3 branch to D2. A D5 investigation is a separate research obligation, not a stronger label for an individual successful test.

Track a depth vector such as `(retrieval work, probe count, validation work, branch count, relay work)` alongside elapsed time and external resource consumption. Two investigations with equal logical depth can have very different costs.

## 7. Bounded decision loop

```text
freeze task, policy, snapshots, budget and stop conditions
while budget remains:
    enumerate currently eligible actions
    exclude known conflicts and unauthorized actions
    estimate gain, uncertainty and conservative resource requirements
    select an action using the declared policy
    if no action fits: stop with explicit reason
    reserve resources; execute within the action contract
    record actual cost, evidence and provenance
    update decision state without rewriting historical evidence
    localize residuals and enqueue bounded follow-up actions
    stop when task objective or research stopping rule is met
return verdicts, untested candidates, residuals and coverage
```

An exhausted budget is a coverage limitation, not proof that remaining candidates are inferior. A runtime failure is not a semantic counterexample unless the frozen contract makes that failure relevant. Repeated probing must have a bounded retry rule and an explicit exit path.

Asynchronous exploratory branches may return evidence later. They must retain the original task and snapshot references; late evidence must be reconciled against the current revision before affecting decisions.

## 8. Bottom-up example: a shared compatibility residual

Consider three candidate implementations for a digital method task. Candidate A is already admitted and has high estimated task value. Candidates B and C share an unresolved representation constraint. A single deterministic probe can resolve that constraint for both candidates in this artificial world.

A greedy policy that only validates currently admitted candidates spends its budget on A and stops. A dependency-aware policy may instead investigate the shared constraint and then validate B and C. If the probe fails, B and C are rejected without execution. The probe is valuable because it changes the available action set, not because it directly validates a method.

This illustrates a possible CCC: representation compatibility is a shared dependency of multiple candidate branches. The relationship is stipulated here; discovering and qualifying it automatically is future work.

## 9. Executable synthetic fixture

The following Python 3 fixture compares two explicitly defined policies under the same abstract resource budget. It models validation as a deterministic fixture outcome, not actual method execution. Candidate A costs three units to validate; B and C each cost one unit after a shared one-unit probe. All eligible candidates pass the synthetic validation oracle. The policies are not fitted to empirical data.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Candidate:
    name: str
    cost: int
    value: int
    dependency: str | None = None

CANDIDATES = (
    Candidate('A', 3, 5),
    Candidate('B', 1, 3, 'representation'),
    Candidate('C', 1, 3, 'representation'),
)

def run(policy, budget, probe_outcome):
    assert policy in ('greedy', 'dependency')
    assert probe_outcome in ('PASS', 'FAIL', 'UNRESOLVED')
    gate = 'UNRESOLVED'
    tested, rejected, trace = set(), set(), []
    spent = 0
    probed = False
    while spent < budget:
        remaining = budget - spent
        eligible = [c for c in CANDIDATES
                    if c.name not in tested | rejected
                    and (c.dependency is None or gate == 'PASS')
                    and c.cost <= remaining]
        # A deliberately simple dependency-aware heuristic.
        # The policy does not observe the hidden probe outcome in advance.
        if policy == 'dependency' and not probed and remaining >= 3:
            probed = True
            spent += 1
            gate = probe_outcome
            trace.append(('probe', gate, 1))
            if gate == 'FAIL':
                rejected.update(c.name for c in CANDIDATES if c.dependency)
            continue
        if not eligible:
            break
        c = sorted(eligible, key=lambda c: (-c.value/c.cost, c.name))[0]
        spent += c.cost
        tested.add(c.name)
        trace.append(('validate', c.name, c.cost))
    untested = {c.name for c in CANDIDATES} - tested - rejected
    assert spent <= budget
    assert not tested & rejected
    assert all(c.dependency is None or gate == 'PASS'
               for c in CANDIDATES if c.name in tested)
    return dict(spent=spent, validated=sorted(tested),
                rejected=sorted(rejected), untested=sorted(untested),
                value=sum(c.value for c in CANDIDATES if c.name in tested),
                trace=trace)

if __name__ == '__main__':
    g = run('greedy', 3, 'PASS')
    d = run('dependency', 3, 'PASS')
    f = run('dependency', 3, 'FAIL')
    u = run('dependency', 3, 'UNRESOLVED')
    assert g['validated'] == ['A'] and g['value'] == 5
    assert d['validated'] == ['B', 'C'] and d['value'] == 6
    assert f['rejected'] == ['B', 'C'] and not f['validated']
    assert u['untested'] == ['A', 'B', 'C'] and not u['rejected']
    for budget in range(8):
        for outcome in ('PASS', 'FAIL', 'UNRESOLVED'):
            for policy in ('greedy', 'dependency'):
                run(policy, budget, outcome)
    for label, result in [('greedy', g), ('dependency/pass', d),
                          ('dependency/fail', f), ('dependency/unknown', u)]:
        print(label, result)
    print('48 budget/outcome/policy runs completed; assertions passed')
```

Expected results at budget three:

| Policy / world | Spent | Validated | Gate-rejected | Untested | Task value |
|---|---:|---|---|---|---:|
| Greedy / PASS | 3 | A | — | B, C | 5 |
| Dependency / PASS | 3 | B, C | — | A | 6 |
| Dependency / FAIL | 1 | — | B, C | A | 0 |
| Dependency / UNRESOLVED | 1 | — | — | A, B, C | 0 |

Gate rejection is not execution falsification. The failure world shows the opportunity cost of probing: after spending one unit, the policy cannot afford A. The unknown world shows why unresolved evidence must remain unresolved. This is intentionally not a demonstration of universal superiority.

## 10. From local priority to shared decision structures

A Scoring Tree may organize alternative actions and their dependencies. A CCC may express joint or shared constraints across branches. An MDT may organize candidate decisions by compatibility, evidence, cost and task perspective. These are candidate representations, not interchangeable names for a scalar ranking.

In the fixture, the shared representation probe is a dependency node with two outgoing obligations. In a larger system, such nodes may be discovered by comparing counterexample traces. A CDE-style reversible change can introduce a proposed dependency, test its consequences, and roll it back if regression evidence contradicts it.

The value of a shared probe depends on the number of affected candidates, the cost of resolving it, and the likelihood that its result is relevant to the task. Repeated occurrence alone does not establish a valid shared dependency.

## 11. SI–LLM dual-plane decision intelligence

The independent proposal provider and contextual evaluator roles of SPEC-004 remain separate. The evaluator may suggest an ordering, a missing constraint or a low-cost probe. It must record exposure to SI candidates and must not convert its own judgment into an independent oracle verdict.

An independent LLM proposal may reveal a branch absent from the SI hierarchy. The scheduler can allocate a bounded exploration quota to such branches after the common task gate. It should preserve the provenance of shared and unique candidates and avoid counting duplicate implementations as new semantic methods.

Compare evaluator-assisted scheduling against deterministic scheduling with the same candidate set. Compare independent fusion against single-plane discovery under both matched validation budgets and matched end-to-end costs. Otherwise the effects of generation and scheduling cannot be separated.

## 12. Candidate operator: SharedResidualProbeLift@1

**Input:** a frozen task, candidate references, a hypothesized shared residual, dependency witnesses, available probe and remaining budget.

**Preconditions:** the probe is authorized, its result has a declared interpretation, and the dependency is scoped to the affected candidates.

**Transformation:** create a bounded probe action; on PASS release only the obligations actually resolved; on FAIL reject only candidates for which the constraint is necessary; on UNRESOLVED retain uncertainty and record the spent resources.

**Output:** revised action availability, evidence references, residual status, resource trace and follow-up obligations. The operator never emits a validation verdict merely because the probe passes.

**Qualification:** compare against independent per-candidate probes, no-probe scheduling and a generic dependency scheduler on held-out tasks. Test false dependency assertions, changing contexts, correlated evidence and rollback. Human approval and SPEC-006 promotion remain required.

## 13. Comparative research design

| Arm | Policy |
|---|---|
| Q0 | Deterministic fixed ordering |
| Q1 | Greedy task-value/cost scheduling |
| Q2 | Confidence-aware scheduling with exploration quota |
| Q3 | Dependency-aware probing and bounded lookahead |
| Q4 | Q3 plus contextual LLM evaluator |
| Q5 | Q4 plus qualified reusable decision operators |

Use frozen candidate sets to isolate scheduling effects, then separately evaluate end-to-end discovery. Include easy tasks, shared constraints, misleading dependencies, rare high-value candidates and expensive oracles. Randomize task order and pre-register budgets, stopping rules and outcome metrics. Report multiple seeds where stochastic components are used.

Metrics: validated semantic methods, validated implementation variants, task utility, time to first valid result, coverage, unresolved rate, oracle cost, total resource consumption, calibration and regression failures. Plot cumulative valid discoveries against consumed resources rather than relying on one budget point. Report uncertainty and negative results.

For Q5, compare the same expanded method library with and without learned decision operators. Use held-out tasks that were not used to choose weights or discover dependencies. A generic scheduler is a necessary baseline; merely reimplementing established scheduling techniques is not evidence of growing method intelligence.

## 14. Conformance and falsification checklist

The fixture exercises only a subset of these proposed integration checks:

1. Known FAIL never reaches validation execution.
2. UNRESOLVED is not treated as PASS.
3. Probe success does not validate a method.
4. Probe failure is distinguished from execution falsification.
5. Unknown evidence is preserved.
6. Budget is never exceeded.
7. Untested candidates remain visible.
8. A probe cannot read its hidden outcome before execution.
9. Confidence has an explicit claim and scope.
10. Duplicate evidence does not imply independent support.
11. Contradictory evidence is retained.
12. Unknown cost is not silently zero.
13. Hard safety gates cannot be overridden by utility.
14. Policy versions and tie-breaks are reproducible.
15. LLM evaluator exposure is recorded.
16. Late evidence is reconciled with pinned snapshots.
17. Learned operators undergo held-out qualification and rollback tests.
18. Equal-library baselines separate knowledge growth from policy growth.

## 15. Open residuals and explicit leftovers

The principal unresolved question is how to estimate discovery value before a method is known. Proxy metrics such as residual coverage or expected affected branches may be useful, but can reward speculative novelty and unnecessary exploration. A second question is how to compare heterogeneous costs without hiding resource tradeoffs. A third is whether confidence estimates remain calibrated under changing task distributions and selective testing.

Future work includes bounded lookahead, adaptive exploration, confidence calibration, asynchronous scheduling, dynamic cost estimation, learned dependency discovery, and cross-plane evidence accounting. None is required for the first fixed-operation MVP. No real LLM calls, automatic scoring learning, full SI runtime, physical execution or empirical policy superiority are established by this extension.

## 16. Research thesis and relay

> Scoring should govern the allocation of investigation, not the truth of a method. Decision depth should grow with justified uncertainty, value and available resources, not with the size of the search space alone.

The long-term objective is to learn not only which methods work, but which investigation strategies reliably discover useful methods under bounded resources. A validated decision strategy may itself become a method-learning operator, subject to the same evidence and relay discipline as other operators.

### Internal reading path

- [IBMT-005 — Hierarchical Method Transfer MVP](../papers/IBMT-005-Hierarchical-Method-Transfer-MVP-Algorithm.md)
- [IBMT-007 — Growing Transfer Intelligence](../papers/IBMT-007-Growing-Transfer-Intelligence-CCC-and-MDT.md)
- [SPEC-003 — Hierarchical Transfer Kernel](../specs/SPEC-003-Hierarchical-Transfer-Kernel.md)
- [SPEC-004 — Dual Plane and Candidate Fusion](../specs/SPEC-004-SI-LLM-Dual-Plane-and-Candidate-Fusion.md)
- [SPEC-005 — Execution Validation and Evidence](../specs/SPEC-005-Execution-Validation-and-Evidence-Contract.md)
- [SPEC-006 — Transfer Residual and Structural Relay](../specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md)
- [EX-006 — Dual-Plane Comparative Lab](../examples/EX-006-SI-LLM-Dual-Plane-Comparative-Lab.md)
- [EXT-002 — Perspective Lifecycle](EXT-002-Perspective-Lifecycle-and-On-Demand-LLM.md)
- [EXT-003 — Multi-Plane Organization](EXT-003-Multi-Plane-Organizational-Method-Transfer.md)

Related research families include value of information, metareasoning, sequential decision-making, active learning, algorithm portfolios and resource-bounded search. A systematic related-work review and empirical comparison remain open; no novelty claim is made for the individual scheduling mechanisms.
