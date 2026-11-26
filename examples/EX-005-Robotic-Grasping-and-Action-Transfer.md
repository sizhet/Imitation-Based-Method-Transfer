# EX-005 — Robotic Grasping and Action Transfer

**Project:** Imitation-Based Method Transfer (IBMT) · Research Project No. 100  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 · **Initiated:** 2026-11-26  
**Status:** Illustrative, executable symbolic laboratory; physical validation pending  
**License:** Apache-2.0

## 1. Purpose

This example investigates whether a previously validated grasping method can serve as a source for discovering methods applicable to other robot–object–environment configurations. It extends the digital-first research program toward embodied intelligence without requiring the transfer kernel to solve perception, dynamics, motion planning, or feedback control.

The laboratory uses a deliberately finite symbolic world. Its numerical values are dimensionless fixture parameters, not robot specifications, force settings, or safe operating limits. No physical robot is commanded. The example demonstrates the separation of structural admission, action planning, execution authorization, and evidence-based validation.

See [IBMT-008](../papers/IBMT-008-Method-Learning-Closure-and-Domain-Boundaries.md) and [IBMT-009](../papers/IBMT-009-Digital-First-Method-Learning-Hypothesis.md).

## 2. Source method and fixed operation

A reference robot with a parallel-jaw gripper acquires a rigid block from an accessible support. The desired result is a stable, non-damaging grasp, with the object held at a specified symbolic inspection pose. The source is assumed validated **only within the toy fixture**; no physical evidence is asserted.

| Subject-SOS field | Source binding | Meaning |
|---|---|---|
| Subject S | JawRobotA@1 | Robot and gripper capability contract |
| StateA A | BlockClear@1 | Object, pose, support and scene constraints |
| Operation O | AcquireStableGrasp@1 | Acquire and maintain a non-damaging grasp |
| StateB B | HeldAtInspection@1 | Required terminal condition |

The operation specifies the intended transition, not a particular joint trajectory or grip command. It requires retention, object integrity and an authorized terminal pose. A suction operation with a different contact contract is outside this fixed-operation experiment. Merely changing a controller parameter does not establish a new method.

A partial observation such as “robot A can grasp” is useful reference knowledge, but cannot be used as a complete executable transfer source. Unknown object properties are not unconstrained properties.

## 3. Four differential trees

The following trees are authored fixtures under a grasp-acquisition perspective. Indentation denotes parent–child relations, not universal semantic equivalence. All edges are scoped to this laboratory and would require versioned assertions in a production snapshot.

```text
Subject
  JawRobot
    JawRobotA
    JawRobotB
  SuctionRobot
StateA
  JawGraspScene
    BlockClear
      BlockClearNarrow
    CylinderClear
    FragileClear
    BlockObstructed
    UnknownSurface
StateB
  HeldObject
    HeldAtInspection
      HeldAtInspectionPrecision
    HeldAtAlternateInspection
Operation
  ObjectAcquisition
    AcquireStableGrasp
    AcquireBySuction
```

Each tree has an implicit role-specific root. Subject and state trees organize references; they do not modify native robot or scene records. The operation tree is recorded but not traversed for transfer in this MVP. A sibling relation requires distinct nodes sharing an immediate parent; a descendant relation is directional from source to target. Ancestors and unrelated nodes are not admitted by this kernel.

## 4. Structural admission and joint constraints

For a complete source M1 and target M2, require identical operation references and the conjunction of SAME, SIBLING or DESCENDANT relations in S, A and B. See [SPEC-003](../specs/SPEC-003-Hierarchical-Transfer-Kernel.md). Missing mappings produce UNRESOLVED, not PASS. All SAME is imitation; any changed field on an admitted path is transfer.

The toy domain enumerates three subjects, six initial states and three terminal states: 54 tuples. Two subjects and all six initial and three terminal states satisfy the tree relations, yielding 36 relation-pass tuples before joint checks. This is deliberately coarse organization, not a claim of search efficiency.

The plugin then checks known aperture compatibility, access, surface knowledge, and terminal pose capability. A known failure dominates an unresolved check. Only all-PASS tuples become formal SI proposals. A structural relation pass alone is not formal admission under SPEC-003. In particular, a narrow object may be too small for a particular gripper, and a precision terminal state may exceed a robot's capability even when each tree relation passes.

## 5. TaskGraph to ActionGraph

A TaskGraph expresses the obligations: identify the object and scene; establish a feasible contact strategy; acquire the object; establish retention and integrity; establish the terminal condition. An ActionGraph refines these into domain-specific actions with preconditions, postconditions and failure branches.

The symbolic ActionGraph in this lab is `observe -> plan -> approach -> acquire -> inspect -> verify`. It is not a motion program. A real plugin must independently provide collision-free trajectories, sensing, force and torque limits, feedback, protective stops, and recovery behavior. The graph must not authorize execution simply because a transfer proposal exists.

The planner may return NO_PLAN or UNKNOWN without falsifying the method family. A failed trajectory may only falsify that trajectory under the declared conditions. A different implementation of the same method may remain viable.

## 6. Executable symbolic laboratory

The following standard-library Python code is a reference fixture, not the full IBMT runtime. It computes the relation and joint gates, executes an abstract action model, and compares observations with a separately expressed terminal-condition oracle. It intentionally introduces three defective implementations. Run with Python 3.10 or later.

```python
from itertools import product

parents = {
    'S': {'JawRobot': 'root', 'JawRobotA': 'JawRobot',
          'JawRobotB': 'JawRobot', 'SuctionRobot': 'root'},
    'A': {'JawGraspScene': 'root', 'BlockClear': 'JawGraspScene',
          'BlockClearNarrow': 'BlockClear',
          **{x: 'JawGraspScene' for x in
             ('CylinderClear', 'FragileClear', 'BlockObstructed', 'UnknownSurface')}},
    'B': {'HeldObject': 'root', 'HeldAtInspection': 'HeldObject',
          'HeldAtInspectionPrecision': 'HeldAtInspection',
          'HeldAtAlternateInspection': 'HeldObject'}
}
robots = {'JawRobotA': (2, 5, True), 'JawRobotB': (1, 3, False),
          'SuctionRobot': (0, 0, False)}
# width, clear access, known surface, fragile
scenes = {'BlockClear': (3, True, True, False),
          'BlockClearNarrow': (1, True, True, False),
          'CylinderClear': (2, True, True, False),
          'FragileClear': (2, True, True, True),
          'BlockObstructed': (3, False, True, False),
          'UnknownSurface': (2, True, False, False)}
goals = ('HeldAtInspection', 'HeldAtInspectionPrecision',
         'HeldAtAlternateInspection')
source = ('JawRobotA', 'BlockClear', 'HeldAtInspection')

def relation(role, x, y):
    p = parents[role]
    if x not in p or y not in p:
        return 'UNRESOLVED'
    if x == y:
        return 'SAME'
    if p[x] == p[y]:
        return 'SIBLING'
    node = y
    while node in p:
        node = p[node]
        if node == x:
            return 'DESCENDANT'
    return 'FAIL'

def joint(s, a, b):
    lo, hi, precision = robots[s]
    width, clear, known, fragile = scenes[a]
    if not clear or not lo <= width <= hi:
        return 'FAIL'
    if b == goals[1] and not precision:
        return 'FAIL'
    return 'PASS' if known else 'UNRESOLVED'

def execute(t, defect=None):
    s, a, b = t
    if joint(*t) != 'PASS':
        raise ValueError('not admitted')
    fragile = scenes[a][3]
    # Abstract contact strategy; no physical commands or force values.
    gentle = fragile and defect != 'ignore_fragility'
    return {'retained': defect != 'drop',
            'intact': not fragile or gentle,
            'pose': goals[0] if defect == 'wrong_pose' else b}

def oracle(t, observation):
    return (observation['retained'] is True and
            observation['intact'] is True and
            observation['pose'] == t[2])

counts = dict(raw=0, relation_pass=0, rejected=0,
              unresolved=0, admitted=0, imitation=0, transfer=0)
admitted = []
for t in product(robots, scenes, goals):
    counts['raw'] += 1
    r = [relation(k, x, y) for k, x, y in zip('SAB', source, t)]
    if 'FAIL' in r:
        counts['rejected'] += 1
        continue
    if 'UNRESOLVED' in r:
        counts['unresolved'] += 1
        continue
    counts['relation_pass'] += 1
    j = joint(*t)
    if j == 'FAIL':
        counts['rejected'] += 1
    elif j == 'UNRESOLVED':
        counts['unresolved'] += 1
    else:
        counts['admitted'] += 1
        counts['imitation' if t == source else 'transfer'] += 1
        admitted.append(t)
assert counts['raw'] == 54 and counts['relation_pass'] == 36
assert counts['raw'] == counts['admitted'] + counts['rejected'] + counts['unresolved']
assert counts['imitation'] == 1
assert all(oracle(t, execute(t)) for t in admitted)
assert relation('A', 'BlockClearNarrow', 'BlockClear') == 'FAIL'
assert relation('A', 'BlockClear', 'missing') == 'UNRESOLVED'
assert joint('JawRobotA', 'UnknownSurface', goals[0]) == 'UNRESOLVED'
assert joint('JawRobotB', 'UnknownSurface', goals[1]) == 'FAIL'
fragile = ('JawRobotA', 'FragileClear', goals[0])
precise = ('JawRobotA', 'BlockClear', goals[1])
assert not oracle(fragile, execute(fragile, 'ignore_fragility'))
assert not oracle(source, execute(source, 'drop'))
assert not oracle(precise, execute(precise, 'wrong_pose'))
print(counts)
print('All admitted symbolic executions pass; three defects rejected.')
```

## 7. Evidence and oracle boundary

Freeze the fixture, candidate set, implementation variant, terminal predicate and budget before execution. The oracle reads only the terminal observation and target contract; it does not invoke the planner or accept its success flag. This provides separation of functions, not independent physical sensing. Both executor and oracle are authored in the same laboratory and can share modeling errors.

For each admitted tuple record its canonical key (domain, S/A/O/B references, context and contract), source path, implementation revision, fixture revision, observations and oracle result. Record rejected and unresolved tuples separately. The complete evidence envelope in a real implementation must follow [SPEC-005](../specs/SPEC-005-Execution-Validation-and-Evidence-Contract.md).

A passing symbolic case supports only a claim about this fixture and implementation. A deliberately dropped object, damaged object or wrong pose falsifies the corresponding terminal-condition claim within the fixture. Missing sensor data, timeout or unavailable oracle would be INCONCLUSIVE rather than evidence of physical failure. Unexecuted cases remain NOT_TESTED.

## 8. Three counterexamples and residual localization

| Counterexample | Observation | Initial localization |
|---|---|---|
| Ignore fragility | Object retained but integrity false | E-IMPL; possible E-COMPAT |
| Drop | Retention false | E-IMPL; physical cause not established |
| Wrong pose | Retained intact object at wrong pose | E-IMPL / E-SCOPE hypothesis |

Additional pre-execution residuals arise from aperture mismatch, obstructed access, insufficient pose capability and unknown surface. These are not executed failures. A known incompatible tuple is rejected; missing knowledge is retained as unresolved. The initial localization is a hypothesis, not a causal finding. A real experiment would distinguish perception error, contact geometry, control error and environmental disturbance through separate probes.

## 9. CCC and MDT candidates

The aperture constraint couples subject capability and object geometry. The access constraint couples scene geometry and approach strategy. The terminal precision constraint couples subject capability and target state. Fragility couples object properties, contact strategy and terminal integrity. These are candidate CCC structures rather than independent tree relations.

A candidate MDT organizes methods by the joint perspectives of geometry, contact compatibility, scene access and terminal precision. It may reduce repeated rejection or expose useful candidates. Do not materialize every possible cross-product perspective. Use on-demand analysis first; persist a perspective only after recurring evidence and held-out benefit justify its maintenance cost.

## 10. Candidate operator: ContactContractLift@1

**Input:** a validated source grasp method, a target tuple, a versioned object/contact contract, capability evidence and a domain plugin.

**Transformation:** preserve the acquisition operation and its terminal obligations; replace the source-specific contact assumptions with target-specific obligations; request an appropriate contact strategy and a feasible ActionGraph from the plugin. Preserve every changed assumption as a traceable delta.

**Output:** a proposed method variant, planning obligations, evidence references and unresolved constraints. Return UNRESOLVED when required capabilities or object properties are unknown. Do not output actuator commands or automatically authorize execution.

**Qualification:** compare against an unchanged planner, generic parameterized grasp reuse and method-library expansion without the operator. Use held-out object families and scene combinations. Measure validated coverage, planning and verification costs, failures, abstentions and maintenance cost. The operator is a research candidate, not a qualified asset.

## 11. SI–LLM dual-plane extension

Under [SPEC-004](../specs/SPEC-004-SI-LLM-Dual-Plane-and-Candidate-Fusion.md), the SI generator uses the pinned trees while an independent LLM generator receives the same task, allowed domain and operation contract without seeing SI candidates. Resolve LLM references against the registry. Admit only candidates satisfying common hard constraints; retain SI relation outcomes unchanged. An LLM-only proposal can enter the hybrid queue without a tree witness, but not without the common safety and compatibility gates.

After independent generation, a separate contextual evaluator may suggest missing constraints or probes. Agreement is not physical evidence. Record SI-only, shared and LLM-only candidates, budget truncation and information exposure. No LLM calls are executed in this laboratory.

## 12. Domain plugin and closure readiness

| Dimension | Symbolic fixture | Physical deployment requirement |
|---|---|---|
| Expressibility | Explicit tuple and scene fields | Calibrated perception and uncertainty |
| Transferability | Finite authored relations | Evidence-backed capability taxonomy |
| Executability | Abstract action model | Verified planning and feedback control |
| Verifiability | Terminal predicate | Independent sensing and safety monitoring |
| Relayability | Reproducible fixture and trace | Versioned hardware, environment and evidence |

The physical plugin must enforce its own authorization boundary. Simulation success cannot bypass it. Physical experiments require qualified supervision, appropriate safeguarding, independently established operating limits, and an approved test plan. Start with simulation and controlled non-hazardous fixtures; stop on uncertainty or unexpected behavior. No numeric fixture value in this document should be mapped to physical settings.

## 13. Structural relay and growth experiment

Archive the original transfer episode, candidate paths, evidence and residuals under [SPEC-006](../specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md). Propose a versioned structural delta rather than rewriting historical records. Test it on held-out tasks and regressions before human-reviewed publication. Keep rollback references.

Compare A: original library and kernel; B: expanded method library and unchanged kernel; C: the same expanded library plus qualified ContactContractLift. Include a strong conventional parameterized planning baseline. Match budgets and test conditions; report unresolved and failed cases, not just successes. A benefit of C over B would be evidence toward operator learning, subject to confounders and replication. The present fixture does not establish that benefit.

## 14. Conformance checklist

| ID | Required check |
|---|---|
| C01 | Complete source and fixed operation |
| C02 | Partial records excluded from executable source set |
| C03 | Same, sibling and directional descendant relations |
| C04 | Missing mapping unresolved |
| C05 | Known failure dominates unknown |
| C06 | Candidate accounting conserved |
| C07 | Imitation distinguished from transfer |
| C08 | Aperture mismatch rejected |
| C09 | Obstructed access rejected |
| C10 | Unsupported precision rejected |
| C11 | Unknown surface unresolved |
| C12 | Terminal retention independently checked |
| C13 | Terminal integrity independently checked |
| C14 | Terminal pose independently checked |
| C15 | Physical authorization separate from admission |
| C16 | Evidence and implementation versions preserved |
| C17 | Structural updates qualified on held-out tasks |
| C18 | Historical evidence immutable after relay |

The Python fixture exercises the finite relation, compatibility and terminal checks; the remaining integration obligations are specified, not implemented.

## 15. Explicit leftovers and conclusion

Deferred: full schema serialization, registry and scope resolution, operation revision checks in runtime, budget metering, real perception and motion planning, uncertainty propagation, dynamic contact and recovery, independent physical oracle, LLM comparison and automatic operator discovery. The toy action model is intentionally not a physics simulator. Its successful execution is largely by construction; the negative controls demonstrate the terminal predicate's sensitivity to three modeled defects, not real-world robustness.

This example illustrates how a universal method-transfer kernel may remain small while embodied domain plugins carry specialized intelligence. Digital-first learning and embodied intelligence are complementary research directions, not competing claims. The bridge is a sequence of increasingly demanding closure contracts, each supported by evidence appropriate to its domain.

**Next:** [EX-006 — SI–LLM Dual-Plane Comparative Lab](EX-006-SI-LLM-Dual-Plane-Comparative-Lab.md).
