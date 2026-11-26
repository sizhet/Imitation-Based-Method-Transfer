# EXT-005 — From Digital Method Learning to Embodied Intelligence

**IBMT — Imitation-Based Method Transfer**  
**Research Project No. 100 | v0.1.0 | Exploratory Extension**  
**Authors:** Sizhe Tan & GPT-Obot  
**Research initiation:** 2026-11-26  
**License:** Apache-2.0

> Digital-first is a strategy for establishing a controllable method-learning closure, not a claim that intelligence is confined to digital worlds.

## 1. Abstract

IBMT proposes that method intelligence may grow from imitation through constrained transfer, independent validation, residual localization, and the qualification of reusable transfer operators. Its initial research environment is digital because executable contracts, reproducible inputs, and independent oracles can often be constructed at manageable cost. This extension investigates how that architecture might extend to embodied intelligence without confusing digital success with physical competence.

We distinguish transferable method-learning infrastructure from domain-specific perception, dynamics, planning, control, and safety. A staged bridge introduces explicit grounding contracts, uncertainty, execution authorization, and evidence scopes. A small executable symbolic fixture illustrates the distinction between a digitally validated proposal and a physically authorized action. It is not a physics simulator or a robot controller. The extension is non-normative and leaves the fixed-operation MVP unchanged.

## 2. Research thesis and its limits

The digital-first hypothesis is that local breakthroughs in method learning may occur in controllable, executable, verifiable digital environments without requiring comprehensive understanding of the physical world. This is a research strategy, not a theorem about the emergence of general intelligence.

Three claims must be separated:

1. A method-learning architecture can be expressed independently of a particular execution substrate.
2. Some learned structures can be reused across substrates after explicit grounding and qualification.
3. Such reuse improves embodied method discovery under matched resource constraints.

The first is an architectural proposal; the second and third require empirical investigation. Even a successful digital implementation would not establish either of the latter claims. Conversely, a failure in a physical task may expose a missing domain capability rather than invalidate the entire method-learning architecture.

## 3. What transfers and what must be grounded anew

| Component | Candidate transferable structure | Embodied obligation |
|---|---|---|
| Subject-SOS | Typed method records and provenance | Resolve actual agents, objects and observed states |
| Differential trees | Directional relation retrieval | Establish capability-relevant relations |
| Method clusters | Organization of prior episodes | Establish applicability to hardware and environment |
| Candidate fusion | Preserve independent discovery paths | Resolve grounded semantic identities |
| TaskGraph | Goal and dependency structure | Translate goals into feasible action obligations |
| ActionGraph | Planning interface and trace format | Domain-specific trajectory and control planning |
| Evidence contract | Scoped verdicts and reproducibility | Independent physical observations and uncertainty |
| CCC / MDT | Joint-constraint organization | Discover and validate physical coupling |
| Structural Relay | Versioning, qualification and rollback | Track calibration, wear, environment and hardware changes |

The reusable object is often an interface, constraint pattern, or investigation operator rather than a concrete action. A digital algorithm's correctness certificate cannot certify a physical actuator.

## 4. Subject-SOS grounding

Let a source method be M_d = (S_d, A_d, O_d, B_d), and a target method be M_e = (S_e, A_e, O_e, B_e). The bridge requires a versioned grounding relation G between source abstractions and target observations, capabilities and outcomes.

G is not assumed to be a total function or an equivalence. One symbolic state may correspond to many physical configurations; some physical configurations may have no adequate symbolic representation. Grounding may be partial, uncertain, context-dependent, or invalidated by changes in calibration.

The fixed-operation kernel may be reused only when the canonical operation contract is genuinely preserved. If the digital operation is a simulation of grasping rather than grasping itself, it must not be silently identified with physical grasping. A change in operation semantics belongs to the exploratory transformation path in [EXT-001](EXT-001-Beyond-Fixed-Operation-Transfer.md).

A grounding record should include source and target references, observation model, capability assumptions, units, uncertainty bounds, validity interval, environment and hardware revisions, and unresolved obligations. Missing evidence is not a wildcard.

## 5. The five dimensions of closure readiness

| Dimension | Digital closure | Embodied closure |
|---|---|---|
| Expressibility | Explicit data and contracts | Grounded observations and latent-state uncertainty |
| Transferability | Resolved hierarchical witnesses | Capability and environment relevance |
| Executability | Reproducible program execution | Feasible, authorized physical actions |
| Verifiability | Independent oracle or proof | Independent sensing and acceptance criteria |
| Relayability | Versioned artifacts and traces | Calibration, hardware and context provenance |

Readiness is a vector, not a single score. A strong result in one dimension cannot compensate for an absent safety prerequisite in another. The same task may be ready for symbolic exploration but not for physical execution.

## 6. A staged digital-to-embodied bridge

```mermaid
flowchart TD
 A[Digital method closure] --> B[Grounding contract]
 B --> C[Symbolic embodied model]
 C --> D[Physics simulation and model checks]
 D --> E[Hardware-in-loop assessment]
 E --> F[Authorized bounded physical trial]
 F --> G[Independent physical evidence]
 G --> H[Residual localization and relay]
 H --> B
```

Each stage has a separate evidence scope. Simulation success permits further investigation, not automatic promotion to hardware. Hardware-in-loop tests may exercise timing and interfaces without establishing contact mechanics. Physical trials require qualified personnel, appropriate facilities, domain-specific safety assessment and independent authorization. Stages may be skipped only under an explicitly justified domain policy, never by a candidate score alone.

The first practical milestone is a reproducible digital-to-symbolic bridge with explicit unknowns. Physics simulation and hardware integration are subsequent projects, not prerequisites for the initial IBMT kernel.

## 7. Domain plugin architecture

A minimal conceptual plugin exposes the following logical operations. These are proposed interfaces, not implemented APIs.

| Interface | Responsibility |
|---|---|
| resolve_grounding | Resolve symbolic references to scoped domain entities |
| assess_compatibility | Return PASS, FAIL or UNRESOLVED with witnesses |
| propose_action_graph | Produce a bounded plan and explicit obligations |
| assess_execution_readiness | Check domain constraints and missing evidence |
| request_authorization | Refer physical execution to an independent authority |
| collect_observations | Record time-stamped measurements and uncertainty |
| evaluate_outcome | Compare independent observations with a frozen contract |
| localize_residual | Identify affected assumptions, components and evidence |

The plugin does not own the canonical method library. The kernel does not own actuator control. A trusted safety layer may veto a proposed action regardless of the kernel's admission status. LLM-generated plans remain untrusted proposals; they cannot grant execution authority or manufacture sensor evidence.

## 8. Bottom-up example: grasping as a method-transfer problem

[EX-005](../examples/EX-005-Robotic-Grasping-and-Action-Transfer.md) introduces a finite symbolic grasping world. Consider a method originally associated with a rigid block and a target task involving a different object. A hierarchical relation may retrieve the source method. A domain plugin must then assess whether the target geometry, contact conditions, accessibility, agent capability and goal are jointly compatible.

The method proposal might preserve the abstract goal of acquiring a stable grasp while changing its contact contract. This does not specify a safe force, trajectory, or control command. Those quantities require physical models, measurements and qualified engineering assessment.

Suppose a symbolic model reports compatibility, but the object's material properties are unknown. The proposal may remain useful for simulation or a non-actuating information-gathering step. It is not physically executable merely because a related method succeeded previously.

A second case involves a known mismatch between a target capability requirement and the available agent. That mismatch is a scoped rejection, not an invitation to override the requirement using a high score.

## 9. Uncertainty, temporal validity and physical evidence

Digital input records can be frozen; physical observations may become stale between planning and execution. A grounding witness therefore needs a time and context scope. A new object pose, changed tool, calibration update, or environmental disturbance can invalidate earlier readiness evidence.

Distinguish observation uncertainty, model discrepancy, control uncertainty, and missing knowledge. A probability estimate from an LLM is not a calibrated sensor uncertainty. A simulation confidence interval is not automatically a physical error bound.

Physical outcomes should be evaluated against predeclared acceptance criteria, with independent measurements where feasible. Repeated trials under the same setup are not necessarily independent evidence. Failed, interrupted and inconclusive trials must be retained. The absence of a detected failure is not proof of safety.

## 10. Executable symbolic readiness fixture

The following standard-library Python fixture checks a deliberately simplified policy. Its inputs are synthetic facts; it performs no physical calculations, hardware communication, or authorization. `REVIEW_READY` means only that the modeled prerequisites are present for an external review, never that execution is permitted.

```python
from itertools import product

P, F, U = 'PASS', 'FAIL', 'UNRESOLVED'


def conjunction(values):
    if F in values:
        return F
    if U in values:
        return U
    return P


def review_status(grounding, compatibility, simulation, sensing,
                  safety_review, fresh):
    facts = (grounding, compatibility, simulation, sensing, safety_review)
    if any(v not in (P, F, U) for v in facts):
        raise ValueError('invalid evidence status')
    gate = conjunction(facts)
    if gate == F:
        return 'BLOCKED'
    if gate == U or not fresh:
        return 'DEFERRED'
    return 'REVIEW_READY'


counts = dict(BLOCKED=0, DEFERRED=0, REVIEW_READY=0)
for facts in product((P, F, U), repeat=5):
    for fresh in (False, True):
        result = review_status(*facts, fresh)
        counts[result] += 1
        # Independent specification by logical cases.
        if result == 'REVIEW_READY':
            assert fresh and all(v == P for v in facts)
        elif result == 'BLOCKED':
            assert any(v == F for v in facts)
        else:
            assert F not in facts and (not fresh or U in facts)
assert counts == dict(BLOCKED=422, DEFERRED=63, REVIEW_READY=1)
assert review_status(P, P, P, U, P, True) == 'DEFERRED'
assert review_status(P, F, P, U, P, True) == 'BLOCKED'
assert review_status(P, P, P, P, P, False) == 'DEFERRED'
try:
    review_status(P, P, 'UNKNOWN_CODE', P, P, True)
except ValueError:
    pass
else:
    raise AssertionError('invalid evidence accepted')
print('486 symbolic cases:', counts)
print('Boundary and invalid-status assertions passed.')
```

The 486 cases enumerate five three-valued prerequisites and two freshness states. The counts are combinatorial consequences of the policy, not measured robot success rates. The logical checks establish consistency with this small policy only. No independent physical oracle is present.

## 11. Residual localization across the bridge

| Observed discrepancy | Candidate localization | Next investigation |
|---|---|---|
| Symbolic state does not match observation | Grounding | Inspect observation and representation assumptions |
| Plan is geometrically infeasible | Planning / capability | Review domain model and task constraints |
| Simulation and measurement disagree | Model discrepancy | Compare scoped model and measurement evidence |
| Valid plan becomes stale | Temporal context | Refresh observations and re-evaluate |
| Outcome cannot be measured reliably | Oracle / observation | Improve independent measurement design |
| Similar failures recur across tasks | Organization / joint constraint | Investigate a candidate CCC or MDT |

These are localization hypotheses, not established causes. Multiple residuals may coexist. SPEC-005 evidence codes and SPEC-006 lifecycle governance remain applicable. An unsafe or failed physical trial must not be repeated merely to obtain more evidence.

## 12. Candidate transfer operator: GroundingContractLift@1

**Inputs:** validated source method reference, target task, source and target operation contracts, grounding witness, domain plugin revision, available resources and evidence scope.

**Preconditions:** canonical references resolve; the source evidence is scoped; the target operation is either preserved or explicitly routed through EXT-001; the plugin is authorized for the requested non-actuating investigation.

**Transformation:** preserve transferable method obligations; replace substrate-specific assumptions with explicit target grounding obligations; attach uncertainty and freshness requirements; generate a bounded candidate plan and unresolved constraints.

**Outputs:** target proposal, source paths, grounding record, required probes, validation plan, resource record and authorization obligations. The operator never outputs physical execution permission.

**Qualification:** test on held-out tasks, compare against direct domain planning and generic template reuse, check regression and scope boundaries, and retain counterexamples. Promotion requires SPEC-006 governance. This operator is a candidate abstraction, not a learned or validated capability.

## 13. Growing joint structures and organizational planes

The embodied bridge may expose dependencies absent from the digital source representation: capability–geometry, contact–material, timing–observation, and environment–goal coupling. Such dependencies can motivate new perspectives, CCC structures and MDT indexes.

Following [EXT-002](EXT-002-Perspective-Lifecycle-and-On-Demand-LLM.md), begin with on-demand investigation rather than prebuilding every physical perspective. Following [EXT-003](EXT-003-Multi-Plane-Organizational-Method-Transfer.md), preserve native observations and method records while adding organizational views through versioned references. Following [EXT-004](EXT-004-Method-Transfer-Scoring-and-Decision-Depth.md), allocate investigation resources without relaxing safety gates.

A repeated residual may justify a new organizational structure only after independent qualification, demonstrated reuse value, maintenance assessment and approval. Digital and physical evidence must retain separate provenance and scope even when they support a shared abstract constraint.

## 14. Comparative research program

| Arm | Architecture |
|---|---|
| E0 | Direct domain-specific planning without IBMT |
| E1 | Generic template reuse |
| E2 | Fixed-operation IBMT with domain plugin |
| E3 | E2 plus on-demand contextual discovery |
| E4 | E3 plus qualified cross-substrate operators |
| E5 | Same expanded library as E4, without learned operators |

Freeze tasks, domain capabilities, acceptance criteria, and resource budgets before comparison. Use disjoint development and held-out task families. Record generation cost, validation cost, intervention count, unique validated semantic methods, implementation variants, time to first valid proposal, unresolved cases, and unsafe or unauthorized proposal attempts. Compare physical outcomes only where trials are independently approved and comparable.

E4 versus E5 isolates the incremental contribution of learned operators from mere library expansion. E0 and E1 guard against attributing ordinary domain planning or template reuse to IBMT. No arm may bypass a safety gate for experimental symmetry.

## 15. Conformance and implementation roadmap

The following checks are planned integration obligations; only the symbolic policy subset in Section 10 is exercised here.

| ID | Obligation |
|---|---|
| C01 | Resolve versioned source and target identities |
| C02 | Preserve operation identity or declare transformation |
| C03 | Reject invalid grounding references |
| C04 | Preserve unknown grounding as unresolved |
| C05 | Distinguish symbolic from physical evidence |
| C06 | Reject known joint-constraint conflicts |
| C07 | Detect stale observations |
| C08 | Preserve uncertainty and units |
| C09 | Keep planning separate from execution |
| C10 | Require external physical authorization |
| C11 | Prevent score-based safety overrides |
| C12 | Preserve failed and interrupted trials |
| C13 | Use independent outcome measurements |
| C14 | Record hardware and calibration revisions |
| C15 | Bound search and investigation resources |
| C16 | Preserve SI/LLM provenance |
| C17 | Qualify operators on held-out tasks |
| C18 | Support regression, rollback and relay |

Implementation order: digital contract conformance; symbolic plugin; simulator adapter and model discrepancy study; independently supervised hardware-in-loop assessment; bounded physical research where justified. Stop at any stage if the next stage cannot be responsibly validated.

## 16. Open residuals and conclusion

Open questions include how much grounding knowledge can be learned rather than supplied, how to discover useful abstraction boundaries, whether cross-substrate operators reduce total investigation cost, and how to preserve valid evidence when physical conditions change. The most important unresolved question is whether the ability to learn methods itself transfers, rather than only particular methods or templates.

Digital-first research can establish a disciplined experimental foundation. Embodied research can then expose new intelligence residuals and feed them back into that foundation. The bridge is bidirectional: digital methods may inform embodied investigation, while physical counterexamples may reveal missing digital abstractions.

> Transfer the method-learning architecture where justified; ground the method anew where necessary; validate the outcome in the world where the claim is made.

### Related repository documents

- [IBMT-008 — Method Learning Closure and Domain Boundaries](../papers/IBMT-008-Method-Learning-Closure-and-Domain-Boundaries.md)
- [IBMT-009 — Digital-First Method Learning Hypothesis](../papers/IBMT-009-Digital-First-Method-Learning-Hypothesis.md)
- [SPEC-005 — Execution Validation and Evidence Contract](../specs/SPEC-005-Execution-Validation-and-Evidence-Contract.md)
- [SPEC-006 — Transfer Residual and Structural Relay](../specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- Planned figure: `../figures/Fig-009-Digital-First-Method-Learning-Roadmap.png`

**Status:** exploratory extension. No physical experiment, physics simulation, real LLM comparison, autonomous grounding discovery, or held-out operator qualification is claimed. Repository links refer to the planned IBMT layout.
