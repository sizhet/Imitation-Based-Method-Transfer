# EXT-002 — Perspective Lifecycle and On-Demand LLM

**IBMT — Imitation-Based Method Transfer**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | **Research Project:** No. 100  
**Status:** Exploratory extension; not a normative amendment  
**License:** Apache-2.0

## 1. Research thesis

Method transfer requires perspectives under which source and target entities can be meaningfully related. Yet constructing a persistent differential tree for every conceivable perspective would consume resources before their usefulness is known. IBMT should therefore investigate a demand-driven lifecycle in which perspectives can be invoked temporarily, qualified through evidence, and selectively materialized as reusable structural intelligence.

The thesis is not that LLMs eliminate the need for explicit organization. Rather, explicit SI and implicit LLM capabilities may support different stages of perspective discovery, evaluation and consolidation. Persistent organization should be an outcome of demonstrated utility, not an unconditional prerequisite for exploration.

## 2. The organizational resource problem

A subject may be organized by physical form, computational capability, resource requirements, or task role. A state may be organized by representation, semantic identity, accessibility, or compatibility with an operation. These classifications are not interchangeable. Even the same named perspective can have different value for different tasks.

For n entities and p perspectives, a naive dense membership representation may require O(np) entries before accounting for cross-perspective relations, revisions or evidence. This is an illustrative upper-scale model, not a measured complexity of all tree implementations. Sparse indexes and shared structure can reduce cost. The remaining question is whether each additional organization earns its maintenance cost.

The objective is not maximum perspective coverage but useful, bounded, revisable organization.

## 3. Three perspective classes

| Class | Role | Persistence | Authority |
|---|---|---|---|
| Persistent | Repeated retrieval and explicit relation witnesses | Versioned registry and indexes | Only within qualified scope |
| On-demand | Task-specific inspection and exploratory judgment | Task-local trace, optionally retained | Advisory until independently checked |
| Emerging | Candidate organization inferred from recurring residuals | Experimental registry | No production admission authority |

These are operational roles, not intrinsic categories of knowledge. An emerging perspective may be invoked on demand before it becomes persistent. A persistent perspective may be suspended or retired without erasing historical evidence.

## 4. Perspective as a versioned intelligence object

A proposed logical record is:

```yaml
id: identity-projection
revision: 1
role: state_a
scope: stable-object-deduplication
question: Which attributes define identity for this task?
required_inputs: [task_identity_contract, object_schema]
output_kind: relation_or_compatibility_hypothesis
status: EMERGING
origin: residual_analysis
evidence_refs: []
known_limits: [missing_identity_contract]
maintenance_owner: human_reviewer
```

This is an extension sketch, not a new SPEC-001 schema. A perspective should declare its question, domain, scope, required evidence, output meaning, provenance and limits. A materialized tree additionally needs the snapshot, role, node and edge semantics required by SPEC-002. A cross-role compatibility perspective may instead be represented as a joint gate or a candidate CCC/MDT; it need not be forced into a single-role tree.

## 5. On-demand invocation and bounded servo

The task controller first queries applicable persistent perspectives. A known failure remains a failure; an unresolved relation is not converted into a pass by a fluent explanation. An on-demand request may be triggered by missing evidence, competing interpretations, recurring incompatibility, or an explicit exploration budget.

A request should contain the frozen task, source and target references, fixed operation, unresolved question, permitted evidence, output schema, and resource limit. The response should identify a proposed perspective, assumptions, evidence references, predicted compatibility, uncertainty, and a discriminating test. Unsupported assertions remain hypotheses.

The controller may use deterministic rules, a specialist plugin, or an LLM. LLM invocation is optional. It should not be required for every candidate. Timeouts, malformed output and missing evidence produce unresolved results, not silent admission. A bounded asynchronous question thread may explore alternatives without blocking the main execution path; its results must be checked against the task snapshot before reuse.

## 6. Two distinct LLM roles

**Contextual evaluator:** receives a selected SI candidate and a localized question. It may propose constraints, prioritize tests or identify missing perspectives. It must not silently rewrite the candidate or claim that a prediction is validation.

**Independent proposal provider:** receives the common frozen task without prior SI candidate exposure, and independently proposes methods or perspectives. Its candidates enter the hybrid queue through the common task gate in SPEC-004, with provenance preserved. They do not acquire a fabricated SI relation witness.

Information isolation is an experimental control, not proof of statistical independence. Shared training data, common task descriptions and common human assumptions can create correlated errors. Record model version, prompt, exposure, tool access, resource consumption and raw outputs when available. Treat retrieved or generated text as untrusted data; do not grant execution or registry mutation authority to it.

## 7. Lifecycle and transition governance

```mermaid
flowchart TD
    A[Task-local demand] --> B[On-demand hypothesis]
    B --> C[Independent probe]
    C --> D[Evidence and residual archive]
    D --> E[Emerging perspective]
    E --> F[Held-out qualification]
    F --> G[Human-approved persistent revision]
    F --> H[Defer or reject]
    G --> I[Monitor and regress]
    I --> J[Suspend or retire]
    I --> K[Propose revised perspective]
    K --> F
```

The lifecycle is not an automatic promotion pipeline. A single successful probe may justify retaining a trace, not materializing a tree. Repeated evidence must be deduplicated by episode and checked for common origin. Promotion requires a defined scope, independent validation, held-out utility, maintenance assessment, regression checks and explicit approval. Retirement removes active authority, not historical records. Rollback restores a prior qualified revision without rewriting past decisions.

## 8. Bottom-up example: identity is a task perspective

EX-003 transfers stable first-occurrence deduplication from integers to structured records. A whole-object equality perspective fails when two records share an event ID but differ in payload. An ID-only perspective can also fail when identity is defined by a pair such as (SKU, warehouse).

The first residual motivates an on-demand question: which fields define identity under the task contract? The second reveals that the answer may be a composite projection. A useful emerging perspective is therefore not the rule 'always use ID', but a contract-governed identity projection.

A possible persistent artifact is an index of validated identity contracts and a reusable compatibility gate. The identity projection remains task-specific. A candidate operator such as IdentityProjectionLift@1 can preserve the stable traversal invariant while binding a new projection, but its applicability must be independently qualified. Generic function reuse is a necessary comparison baseline.

## 9. Cross-dimensional organization

EX-004 exposes mixed variable witnesses; EX-005 exposes gripper–geometry and contact–fragility constraints. In each case, individually plausible relations do not imply joint compatibility. The common structural pattern motivates a candidate joint-binding perspective, not a claim that logical variables and physical contacts are semantically identical.

CCC and MDT may become useful organizational forms when repeated evidence identifies stable dependencies across dimensions. A perspective may first be represented as a task-local predicate, then as a reusable joint constraint, and only later as an indexed multidimensional structure if retrieval demand warrants it. Native method records remain unchanged; organizational planes reference their pinned identities.

## 10. Resource-aware promotion

For a horizon H, an illustrative net-utility model is

    U = H * f * (c_on_demand - c_lookup) - c_build - H * c_maintenance - c_regression

where f is expected applicable requests per period and costs are measured in a consistent unit. This model omits uncertainty, opportunity costs and benefits such as error reduction; those should be reported separately or incorporated explicitly. Positive estimated utility is not sufficient for promotion. Correctness, scope, evidence and approval are hard gates. Unknown costs should not be treated as zero.

A low-frequency high-consequence perspective may warrant persistence for safety even if direct compute savings are negative. Conversely, frequent but unreliable judgments should not become authoritative merely because caching is cheap. The MVP can use explicit thresholds rather than a learned scoring system.

## 11. Executable synthetic lifecycle fixture

The following Python 3 standard-library fixture illustrates episode deduplication, evidence gating, held-out qualification and cost sensitivity. It uses manually supplied evidence and cost units; it does not call an LLM or build a differential tree. The thresholds are illustrative extension policy, not IBMT normative defaults.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Episode:
    id: str
    origin: str
    verified: bool
    relevant: bool


def qualify(episodes, heldout, costs, approved=False):
    unique = {}
    for e in episodes:
        if e.id in unique and unique[e.id] != e:
            return 'UNRESOLVED_CONFLICT'
        unique[e.id] = e
    support = {e.origin for e in unique.values()
               if e.verified and e.relevant}
    if len(support) < 3:
        return 'ON_DEMAND'
    if not heldout or any(x is None for x in heldout):
        return 'EMERGING'
    if not all(heldout):
        return 'DEFERRED'
    if costs is None:
        return 'EMERGING'
    horizon, freq, demand, lookup, build, maintenance, regression = costs
    if any(x < 0 for x in costs):
        raise ValueError('negative cost')
    utility = horizon * freq * (demand - lookup) - build - horizon * maintenance - regression
    if utility <= 0:
        return 'DEFERRED'
    return 'PERSISTENT' if approved else 'QUALIFIED_PENDING_APPROVAL'


e = [Episode(str(i), 'origin'+str(i), True, True) for i in range(3)]
cheap = (10, 4, 5, 1, 20, 2, 5)
expensive = (10, 1, 2, 1, 20, 2, 5)
assert qualify([e[0]]*3, [True], cheap, True) == 'ON_DEMAND'
assert qualify(e, [], cheap, True) == 'EMERGING'
assert qualify(e, [True, None], cheap, True) == 'EMERGING'
assert qualify(e, [True, False], cheap, True) == 'DEFERRED'
assert qualify(e, [True], None, True) == 'EMERGING'
assert qualify(e, [True], expensive, True) == 'DEFERRED'
assert qualify(e, [True], cheap) == 'QUALIFIED_PENDING_APPROVAL'
assert qualify(e, [True], cheap, True) == 'PERSISTENT'
assert qualify(e+[Episode('0','other',False,True)], [True], cheap) == 'UNRESOLVED_CONFLICT'
assert qualify([Episode(str(i),'same',True,True) for i in range(3)], [True], cheap, True) == 'ON_DEMAND'
print('10 synthetic lifecycle assertions passed')
```

Distinct origin labels are only a proxy for evidence diversity; they do not establish independence. Held-out booleans stand for externally evaluated results, not an implemented oracle. A production system must verify the evidence references, scope and task separation rather than trust these flags.

## 12. Comparative experiment design

Freeze a task suite, initial library, candidate budget and validation oracle. Split development and held-out tasks by task family or provenance, not merely random duplicate records. Compare:

| Arm | Policy |
|---|---|
| P0 | Fixed persistent perspectives only |
| P1 | Broad pre-materialized perspectives |
| P2 | Fixed perspectives plus bounded on-demand deterministic rules |
| P3 | Fixed perspectives plus bounded on-demand LLM evaluation |
| P4 | P3 plus evidence-qualified perspective promotion |

P4 must be evaluated on a later held-out batch with the promoted snapshot frozen. Include a control with the same expanded method library but no new perspective organization to isolate organization effects. Compare under both matched validation budgets and reported total resource costs. Record candidate coverage, validated semantic methods, time to first valid method, false admission, unresolved fraction, storage, build and maintenance cost, LLM tokens and latency, and human review effort. Report implementation variants separately from semantic method identities.

A useful outcome could be equal validated coverage at lower total cost, improved coverage at comparable cost, or better localization of failures. Negative results are equally informative. No improvement is assumed in advance.

## 13. Failure modes and explicit leftovers

| Failure mode | Required response |
|---|---|
| Perspective proliferation | Bound active indexes; review marginal utility |
| LLM hallucinated relation | Preserve hypothesis; require independent witness |
| Same evidence repeated | Deduplicate and inspect common provenance |
| Task-specific overfitting | Hold out distinct task families |
| Perspective drift | Version scope and regress prior decisions |
| Conflicting perspectives | Preserve disagreement; localize task relevance |
| Missing context | Return unresolved; request evidence |
| Unsafe or stale recommendation | Suspend authority; revalidate against current snapshot |

Open problems include automated perspective discovery, cost prediction, causal attribution of improved search, cross-plane consistency, evidence diversity, and principled retirement. This extension does not solve these problems or introduce unrestricted self-modification.

## 14. MVP integration and conformance

The first implementation can use a small persistent registry, a task-local question interface, an append-only evidence log and a human-reviewed promotion queue. No dynamic tree construction is required initially. SPEC-003 remains fixed-operation and uses only its pinned organization snapshot. A newly promoted perspective becomes available in a subsequent explicitly versioned run, never midway through a frozen run.

Planned integration checks include: task scope mismatch; missing evidence; duplicate episode; conflicting episode; correlated provenance; unresolved LLM output; exposure isolation; unchanged candidate identity; fixed-operation preservation; budget exhaustion; held-out failure; cost uncertainty; approval requirement; snapshot pinning; regression failure; retirement; rollback; and provenance replay. The ten fixture assertions cover only a subset of these obligations.

## 15. Testable hypotheses and relay

- H-P1: bounded on-demand evaluation reduces unnecessary persistent organization relative to broad pre-materialization at comparable validated coverage.
- H-P2: evidence-qualified promotion reduces repeated evaluation cost on held-out tasks without increasing false admission.
- H-P3: cross-role residuals identify reusable joint constraints more effectively than frequency-only promotion.
- H-P4: independent LLM proposal generation and contextual evaluation exhibit distinguishable contributions under controlled budgets.

These hypotheses require real experiments. Relay packages should include the original task, candidate paths, perspective question, evidence, counterexamples, costs, proposed revision, qualification results and explicit leftovers. Follow SPEC-006 for localization, promotion, regression and rollback. Preserve unsuccessful perspectives as searchable research records where appropriate.

## 16. Research positioning and related documents

This extension connects IBMT to On-Demand Servo, AQSI, Mountain-Echo Search, Multi-Plane Organizational Intelligence, MET and DGML-IFL. It proposes a bridge from task-driven questioning to durable organization, rather than a replacement for existing indexing, caching, active learning or knowledge engineering. A systematic comparison with those fields remains future work.

- [IBMT-006 — Dual-Plane Method Transfer](../papers/IBMT-006-Heterogeneous-SI-LLM-Dual-Plane-Method-Transfer.md)
- [IBMT-007 — Growing Transfer Intelligence](../papers/IBMT-007-Growing-Transfer-Intelligence-CCC-and-MDT.md)
- [SPEC-002 — Method Cluster and Differential Tree Schema](../specs/SPEC-002-Method-Cluster-and-Differential-Tree-Schema.md)
- [SPEC-004 — Dual Plane and Candidate Fusion](../specs/SPEC-004-SI-LLM-Dual-Plane-and-Candidate-Fusion.md)
- [SPEC-005 — Execution and Evidence](../specs/SPEC-005-Execution-Validation-and-Evidence-Contract.md)
- [SPEC-006 — Residual and Structural Relay](../specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md)
- [EX-006 — Comparative Lab](../examples/EX-006-SI-LLM-Dual-Plane-Comparative-Lab.md)
- Planned figure: `../figures/Fig-007-Perspective-Lifecycle-and-Growing-Intelligence.png`
- Next extension: [EXT-003 — Multi-Plane Organizational Method Transfer](EXT-003-Multi-Plane-Organizational-Method-Transfer.md)

> A perspective should become persistent because its qualified reuse justifies organization, not merely because it can be imagined. On-demand intelligence explores; evidence governs; structural relay consolidates.
