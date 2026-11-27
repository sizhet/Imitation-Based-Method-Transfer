# SPEC-006 — Transfer Residual and Structural Relay

**Project:** IBMT — Imitation-Based Method Transfer  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** 0.1.0  
**Status:** Proposed MVP specification; runtime conformance pending  
**Research Project:** No. 100  
**License:** Apache-2.0

## 1. Purpose and normative scope

This specification defines the evidence-governed interface through which method-transfer experience becomes reusable structural intelligence. It closes the six-specification IBMT architecture by connecting the outcomes of generation, execution and validation to subsequent organization, discovery and transfer.

A residual is an explicitly represented difference, limitation or unresolved obligation relative to a declared expectation. A structural relay is a versioned proposal to carry the knowledge obtained from such experience into a subsequent method-learning cycle. Neither a residual nor a relay proposal authorizes an automatic mutation of the active knowledge base.

The initial MVP MUST support manual localization, immutable evidence references, candidate structural changes, independent qualification and controlled publication. Automated CCC/MDT discovery is optional future work. MUST, MUST NOT, SHOULD and MAY have the normative meanings established in SPEC-001.

## 2. Dependencies and invariants

- [SPEC-001](SPEC-001-Subject-SOS-Method-Schema.md): native method records and semantic identity.
- [SPEC-002](SPEC-002-Method-Cluster-and-Differential-Tree-Schema.md): clusters, differential trees and organizational snapshots.
- [SPEC-003](SPEC-003-Hierarchical-Transfer-Kernel.md): fixed-operation admission, witnesses and bounded search.
- [SPEC-004](SPEC-004-SI-LLM-Dual-Plane-and-Candidate-Fusion.md): independent generation, fusion and provenance.
- [SPEC-005](SPEC-005-Execution-Validation-and-Evidence-Contract.md): scoped validation claims, evidence and verdicts.
- [IBMT-007](../papers/IBMT-007-Growing-Transfer-Intelligence-CCC-and-MDT.md): research basis for operator accumulation.

Historical records, verdicts, relation witnesses and generation provenance MUST remain immutable. A new interpretation MUST reference, not overwrite, the old record. Native method identity and organizational identity remain separate. The baseline kernel MUST retain its original relation semantics; extensions are explicitly versioned profiles.

## 3. Relay architecture

![Growing transfer intelligence](../figures/Fig-007-Perspective-Lifecycle-and-Growing-Intelligence.png)

```mermaid
flowchart TD
    E[Transfer episodes and evidence] --> R[Residual ledger]
    R --> H[Localization hypotheses]
    H --> P[Bounded probes]
    P --> C[Candidate structural delta]
    C --> V[Independent qualification]
    V -->|Qualified| G[Publication gate]
    V -->|Rejected or inconclusive| R
    G --> N[New immutable snapshot]
    N --> T[Next transfer task]
    T --> E
```

The relay layer is a consumer of evidence and a producer of candidate changes. It is not an alternative oracle or a replacement for the execution contract.

## 4. Transfer episode and provenance

A transfer episode is the bounded historical unit of learning. Its logical interface is:

```text
TransferEpisode = (
    episode_ref, task_ref, source_method_refs,
    registry_snapshot_ref, organization_snapshot_ref,
    generation_run_refs, proposal_refs, variant_refs,
    validation_claim_refs, evidence_refs,
    resource_accounting_ref, residual_refs
)
```

References use the SPEC-001 `{id, revision}` convention. A record MAY describe an incomplete attempt. Missing validation evidence MUST remain missing; it cannot be replaced by a fabricated negative verdict. Different paths to the same target MUST remain traceable. The episode links the paths, not merely the deduplicated target.

## 5. Residual semantics and classification

A residual MUST identify its expectation, observation (or explicit absence of observation), scope and origin. It MUST distinguish a measured difference from an attribution hypothesis. A successful attempt may expose a discovery residual, while an unsuccessful attempt may expose only a resource limitation.

The following origin families are local to this specification; upstream error codes MUST be preserved verbatim.

| Family | Typical trigger | Initial interpretation |
|---|---|---|
| REPRESENTATION | Missing or ambiguous binding | Knowledge or schema obligation |
| ORGANIZATION | Missing mapping or disputed edge | Possible organizational gap |
| GENERATION | Candidate not reached within budget | Search or coverage obligation |
| HYBRID | SI-only, LLM-only or conflicting variants | Difference in discovery paths |
| COMPATIBILITY | Independently admissible fields fail jointly | Possible missing joint condition |
| EXECUTION | Build, dependency or implementation error | Artifact or environment issue |
| VALIDATION | Oracle conflict, counterexample or missing observation | Scoped evidence obligation |
| RESOURCE | Budget exhaustion | Incomplete exploration |
| GOVERNANCE | Version, permission or integrity violation | Publication or safety issue |

SPEC-005 codes E-PREP, E-SCOPE, E-IMPL, E-COMPAT, E-ORACLE, E-RESOURCE, E-OBS, E-STRUCT and E-SEC MUST be retained where supplied. A family is an index, not a causal verdict. One residual may have multiple competing localization hypotheses.

## 6. Residual record schema

The following JSON Schema Draft 2020-12 defines the exchange envelope for a residual. Semantic checks in Section 7 are additional requirements.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$defs": {
    "ref": {
      "type": "object",
      "required": [
        "id",
        "revision"
      ],
      "properties": {
        "id": {
          "type": "string",
          "minLength": 1
        },
        "revision": {
          "type": "integer",
          "minimum": 1
        }
      },
      "additionalProperties": false
    }
  },
  "type": "object",
  "required": [
    "residual_ref",
    "episode_ref",
    "scope_ref",
    "origin_ref",
    "family",
    "upstream_codes",
    "expectation",
    "observation",
    "evidence_refs",
    "attribution",
    "hypotheses",
    "status",
    "next_probe"
  ],
  "properties": {
    "residual_ref": {
      "$ref": "#/$defs/ref"
    },
    "episode_ref": {
      "$ref": "#/$defs/ref"
    },
    "scope_ref": {
      "$ref": "#/$defs/ref"
    },
    "origin_ref": {
      "$ref": "#/$defs/ref"
    },
    "family": {
      "enum": [
        "REPRESENTATION",
        "ORGANIZATION",
        "GENERATION",
        "HYBRID",
        "COMPATIBILITY",
        "EXECUTION",
        "VALIDATION",
        "RESOURCE",
        "GOVERNANCE"
      ]
    },
    "upstream_codes": {
      "type": "array",
      "items": {
        "type": "string",
        "minLength": 1
      },
      "uniqueItems": true
    },
    "expectation": {
      "type": "string",
      "minLength": 1
    },
    "observation": {
      "type": [
        "string",
        "null"
      ],
      "minLength": 1
    },
    "evidence_refs": {
      "type": "array",
      "items": {
        "$ref": "#/$defs/ref"
      },
      "uniqueItems": true
    },
    "attribution": {
      "enum": [
        "unassigned",
        "suspected",
        "established"
      ]
    },
    "hypotheses": {
      "type": "array",
      "items": {
        "type": "string",
        "minLength": 1
      },
      "uniqueItems": true
    },
    "status": {
      "enum": [
        "OPEN",
        "PROBING",
        "LOCALIZED",
        "DEFERRED",
        "RESOLVED",
        "SUPERSEDED"
      ]
    },
    "next_probe": {
      "type": [
        "string",
        "null"
      ],
      "minLength": 1
    }
  },
  "additionalProperties": false,
  "allOf": [
    {
      "if": {
        "properties": {
          "attribution": {
            "const": "established"
          }
        }
      },
      "then": {
        "properties": {
          "evidence_refs": {
            "minItems": 1
          },
          "hypotheses": {
            "minItems": 1
          },
          "observation": {
            "type": "string"
          }
        }
      }
    },
    {
      "if": {
        "properties": {
          "status": {
            "enum": [
              "LOCALIZED",
              "RESOLVED"
            ]
          }
        }
      },
      "then": {
        "properties": {
          "attribution": {
            "const": "established"
          }
        }
      }
    }
  ]
}
```

Illustrative fixture (not experimental evidence):

```json
{
  "residual_ref": {
    "id": "residual_ref",
    "revision": 1
  },
  "episode_ref": {
    "id": "episode_ref",
    "revision": 1
  },
  "scope_ref": {
    "id": "scope_ref",
    "revision": 1
  },
  "origin_ref": {
    "id": "origin_ref",
    "revision": 1
  },
  "family": "COMPATIBILITY",
  "upstream_codes": [
    "E-COMPAT"
  ],
  "expectation": "Ordering and equality agree under timestamp normalization.",
  "observation": "A hypothetical in-scope counterexample is recorded.",
  "evidence_refs": [
    {
      "id": "fixture-evidence",
      "revision": 1
    }
  ],
  "attribution": "suspected",
  "hypotheses": [
    "Comparator and equality use different representations."
  ],
  "status": "OPEN",
  "next_probe": "Compare normalized instants against an independent linear scan."
}
```

## 7. Semantic conformance and residual lifecycle

All references MUST resolve to the declared immutable revisions. Evidence MUST be relevant to the expectation and scope. An established attribution requires an independently reviewed localization argument; a nonempty evidence array alone is insufficient. Hypotheses MUST be treated as data, not executable instructions.

| State | Meaning | Permitted next states |
|---|---|---|
| OPEN | Obligation recorded | PROBING, DEFERRED, SUPERSEDED |
| PROBING | Bounded investigation underway | OPEN, LOCALIZED, DEFERRED, SUPERSEDED |
| LOCALIZED | Scoped attribution established | RESOLVED, PROBING, DEFERRED, SUPERSEDED |
| DEFERRED | Explicitly postponed | OPEN, SUPERSEDED |
| RESOLVED | Declared obligation discharged | SUPERSEDED |
| SUPERSEDED | Replaced by linked record | None |

Every transition creates a new revision and records actor, reason, evidence and predecessor. A reopened resolved obligation is a new linked record, not an alteration of historical closure. Resolution may consist of a verified repair, a confirmed limitation or an explicitly accepted boundary. Deferral is not resolution. A superseding record MUST be addressable.

## 8. Localization and bounded probing

Localization separates the point at which a discrepancy is observed from its cause. A failed candidate may involve multiple layers: semantic binding, tree relation, joint constraint, implementation, environment or oracle. The system MUST NOT infer a tree defect solely from a failed execution.

```text
localize(residual, episode, budget):
    resolve pinned references or return integrity error
    enumerate bounded competing hypotheses
    for hypothesis in declared deterministic order:
        if budget exhausted: return open obligation
        choose a discriminating probe
        freeze probe scope, criterion and cost limit
        execute through SPEC-005 when applicable
        archive positive, negative and inconclusive observations
        update hypothesis support without deleting alternatives
    return scoped localization report and remaining obligations
```

A probe MUST identify which hypotheses its outcomes can distinguish. If no affordable discriminating probe exists, defer with a reason. Human review MAY supply a structural argument for a configuration defect; it MUST record the actual witness. Budget exhaustion MUST NOT be interpreted as disproof.

## 9. Hybrid discovery residuals

The SI-only and LLM-only sets from SPEC-004 are discovery differences, not automatic error labels. Their interpretation MUST account for common task scope, actual input exposure, resource limits, incomplete runs and candidate canonicalization. Shared candidates may share errors.

A validated LLM-only variant can motivate a new perspective or constraint. It cannot establish that a specific proposed edge is semantically valid. A validated SI-only variant may motivate a better LLM task representation, but it does not prove a general LLM limitation. Retain the original independent generation results before contextual evaluation.

## 10. Structural relay package

A relay package is an independently reviewable candidate change. Its logical interface is:

```text
RelayPackage = (
    relay_ref, parent_snapshot_ref, episode_refs, residual_refs,
    supporting_evidence_refs, opposing_evidence_refs,
    change_kind, delta_ref, applicability_scope_ref,
    assumptions, expected_benefit, known_risks,
    qualification_plan_ref, rollback_target_ref,
    author_ref, status
)
```

Supported change kinds are METHOD_PROMOTION, TREE_DELTA, CLUSTER_DELTA, PERSPECTIVE_DELTA, CCC_DELTA, MDT_DELTA and OPERATOR_DELTA. The package MUST declare exact affected objects and expected revisions. A package MAY contain coordinated changes if they are qualified and published atomically. It MUST NOT silently change Operation identity or baseline admission semantics. Such a change requires a separately declared extension profile.

A package MUST include opposing evidence when known, even if it weakens the proposal. Its expected benefit is a hypothesis until qualified. Cross-project relay MAY use the same logical envelope with explicit dependency and licensing information.

## 11. CCC and MDT local interfaces

These interfaces are IBMT-specific projections, not redefinitions of the broader SI concepts.

```text
CCCFragment = (
    fragment_ref, context_ref, condition_refs,
    dependency_refs, coordination_rule_ref,
    positive_evidence_refs, negative_evidence_refs,
    unresolved_conditions, applicability_scope_ref
)
MDTFragment = (
    fragment_ref, perspective_ref, granularity_ref,
    native_object_refs, differential_relation_refs,
    witness_refs, scope_ref, snapshot_ref
)
```

CCC coordinates conditions that may not be adequately represented by independent field trees. Positive coordination may recommend jointly supported conditions; negative coordination may block an incompatible combination under an established hard constraint; alternating coordination may request a probe before deciding. Unknown conditions MUST remain unresolved rather than defaulting to true.

MDT organizes method-relevant differences across perspectives and granularities. A projection MUST preserve native identity and its provenance. A new perspective does not rewrite the old tree. The baseline four trees continue to conform to SPEC-002; richer graph structures belong to an explicitly separate extension.

## 12. Transfer operator contract

A transfer operator is a versioned procedure for discovering or refining future methods, not merely a stored target method.

```text
TransferOperator = (
    operator_ref, profile_ref, input_contract_ref,
    applicability_predicate_ref, transformation_ref,
    output_contract_ref, resource_limit_ref,
    ccc_refs, mdt_refs, provenance_refs,
    qualification_evidence_refs, limitations
)
```

An operator MUST declare whether it retrieves, adapts, generates, filters or schedules candidates. Its output is a proposal, not a validated method. It MUST be bounded, traceable and subject to the same downstream validation contract. The fixed-operation profile MUST reject or route operation-changing outputs to a separate extension. An operator that filters candidates MUST preserve an audit trail of exclusions and distinguish established constraints from heuristic preferences.

The initial MVP MAY use manually authored operators and a small registry. Automatic operator synthesis is not a prerequisite for demonstrating operator reuse.

## 13. Perspective lifecycle

| Class | Role | Promotion condition |
|---|---|---|
| On-Demand | Temporary contextual analysis | No automatic persistence |
| Emerging | Recurrent, evidence-supported candidate organization | Explicit qualification required |
| Persistent | Versioned, reusable organization | Structural checks and held-out reuse evidence |

Repeated residuals SHOULD be grouped by scope and mechanism, not wording alone. Repetition is not independent evidence if all records derive from one underlying case. A perspective may be retired when redundant, invalidated or too expensive; historical references remain resolvable. Maintenance cost MUST be included in claims of improved efficiency.

## 14. Qualification and publication gate

Qualification MUST separate development evidence from held-out evaluation. For a structural repair, test the claimed defect, topology, affected witnesses and regressions. For an operator or perspective claiming learning benefit, additionally compare held-out discovery under declared matched budgets against the unchanged baseline. Thresholds, task splits and metrics MUST be frozen before qualification. A failed held-out test cannot be converted into a pass by changing thresholds after observation; a revised proposal needs a fresh evaluation.

```text
qualify(package, active_snapshot, plan):
    verify identity, permissions, provenance and scope
    require package.parent_snapshot == active_snapshot
    apply delta to isolated staging snapshot
    run schema and semantic conformance
    run affected structural and behavioral regressions
    run independent qualification plan within budget
    if any mandatory check fails: return REJECTED
    if any mandatory evidence missing: return INCONCLUSIVE
    return QUALIFIED with immutable evidence references
```

A QUALIFIED package still requires explicit publication approval by the configured authority. The initial MVP uses human approval. Publication MUST compare the active snapshot with the qualified parent atomically; a stale parent requires rebase and requalification. No partial coordinated delta may become active. Rollback publishes a new activation event referencing an intact prior snapshot; it never deletes evidence or rewrites the historical sequence.

## 15. Relay lifecycle and resource accounting

```text
DRAFT -> PROPOSED -> QUALIFYING -> QUALIFIED -> PUBLISHED
                         |             |
                         +-> REJECTED  +-> DEFERRED
                         +-> INCONCLUSIVE
PUBLISHED -> RETIRED (via a new publication event)
```

Revisions of rejected, deferred or inconclusive packages MAY be submitted as new linked proposals. The ledger MUST preserve each decision and its rationale. Qualification, storage, indexing, maintenance, regression, human review and LLM use SHOULD be separately accounted for. A budget MUST be finite for every automated run. No background process may promote an unreviewed delta.

## 16. Worked laboratory: ordered search

Consider the SPEC-005 timestamp example. The source method uses binary search on sorted integers. A target variant compares timestamps by display text while equality uses normalized instants. Suppose an independent oracle identifies an in-scope mismatch. This is a hypothetical fixture, not a measured result.

1. Preserve the original structural admission and the variant-specific falsification.
2. Record E-COMPAT and E-IMPL as competing localization possibilities, without assuming both are established.
3. Probe comparator consistency, sorting and equality using an independently specified normalized-instant reference.
4. If supported, propose a CCC fragment requiring ordering and equality consistency for this operation contract.
5. Propose an operator that adapts comparator bindings and requests consistency tests before execution.
6. Qualify the operator on held-out ordered domains, including duplicates, empty inputs and a declared NaN policy where relevant.
7. Compare against the unchanged kernel and a library-only accumulation baseline. Preserve all regressions and costs.
8. Publish only the scoped qualified delta. If the generic binary-search implementation already supports the adaptation, classify the result as reuse rather than a novel algorithm.

The learned object is potentially a reusable adaptation procedure and its conditions, not the timestamp method alone. A single repaired variant cannot establish general operator growth.

## 17. Measuring structural learning

The evaluation MUST distinguish method-library growth from operator growth. Freeze a held-out task set and compare at least: unchanged baseline, expanded method library without learned operators, and the same expanded library with qualified operators. Match generation and validation budgets; report training and maintenance costs separately. Hybrid variants additionally preserve model and prompt versions and information exposure.

Report validated previously unstored methods, distinct validated variants, attempts, coverage, false admissions, unresolved obligations, time and resource use. Report uncertainty and per-task results, not only averages. A useful operator may improve coverage or reduce cost at comparable coverage; neither result is guaranteed. Avoid counting duplicates or generic instantiations as novel algorithms. If no measurable advantage survives held-out evaluation, retain the negative result and revise or retire the operator.

## 18. Conformance test matrix

The following are required test designs for the proposed reference profile, not executed runtime tests.

| ID | Fixture | Expected result |
|---|---|---|
| C01 | Valid residual envelope | Schema accepts |
| C02 | Zero reference revision | Reject |
| C03 | Established attribution without evidence | Reject |
| C04 | Resolved but suspected attribution | Reject |
| C05 | Missing observation on open residual | Accept explicit null |
| C06 | Unresolved evidence reference | Semantic reject |
| C07 | Evidence from incompatible scope | Reject attribution |
| C08 | Upstream error code | Preserve unchanged |
| C09 | Multiple competing hypotheses | Preserve all |
| C10 | Budget exhausted during probe | Open or deferred, not falsified |
| C11 | Failed implementation with valid relation | Preserve original admission |
| C12 | LLM-only candidate without validation | No structural promotion |
| C13 | Shared SI/LLM candidate | No automatic validation |
| C14 | Same target, distinct paths | Retain both paths |
| C15 | Repeated evidence from same case | No independent support inflation |
| C16 | Deferred residual | Not resolved |
| C17 | Superseded residual without successor | Semantic reject |
| C18 | Mutation of historical verdict | Reject |
| C19 | Tree delta introducing cycle | Reject qualification |
| C20 | Tree delta changing native record | Reject |
| C21 | Unknown CCC condition | Unresolved |
| C22 | MDT projection with missing provenance | Reject |
| C23 | Operator changes fixed Operation | Reject or route extension |
| C24 | Operator emits candidate | Require downstream validation |
| C25 | Unbounded automated operator | Reject |
| C26 | Held-out task leakage | Invalidate qualification |
| C27 | Mandatory regression failure | Reject package |
| C28 | Missing mandatory qualification evidence | Inconclusive |
| C29 | Stale parent snapshot | Block publication |
| C30 | Qualified package without approval | Block publication |
| C31 | Partial coordinated publication | Reject atomically |
| C32 | Rollback | Preserve history and evidence |
| C33 | Retired operator referenced historically | Resolve old revision |
| C34 | Operator and baseline compared at unequal budgets | Flag comparison invalid |

## 19. Security, interoperability and collective learning

Treat generated code, prompts, hypotheses and imported relay packages as untrusted data. Execution requires the SPEC-005 isolation and permission contract. Relay imports MUST verify artifact integrity, declared dependencies, authorization and licensing. Do not expose private evidence through public relay artifacts; publish sanitized fixtures or references where authorized. Redaction MUST be declared and must not imply independent reproducibility when essential evidence is unavailable.

A useful relay contribution SHOULD include a minimal reproducible fixture, the relevant versions, counterexamples, resource accounting, explicit leftovers and a suggested next probe. Independent contributors may propose competing deltas without overwriting one another. The active profile remains a governed selection, not an assertion that alternative organizations are invalid.

## 20. MVP implementation order and explicit leftovers

First implement the append-only episode and residual ledger, reference resolution and manual localization. Next implement staging, qualification, atomic publication and rollback for one curated tree or constraint delta. Then implement a manually authored bounded transfer operator and compare held-out performance with the library-only baseline. Only after these steps investigate automated CCC/MDT formation and cross-plane evolution.

Explicit leftovers: standalone machine-readable schemas for relay packages, CCC/MDT fragments, qualification plans and operators; automated causal localization; calibrated confidence and scoring; distributed relay consensus; automatic perspective discovery; cross-cluster and operation-changing transfer; physical-domain certification. The logical interfaces and lifecycle rules are proposed engineering choices. The embedded residual schema was checked with a Draft 2020-12 validator; one illustrative positive fixture and three negative fixtures were checked. No full runtime, structural qualification or empirical growth experiment has been executed.

## 21. Closing principle

> Preserve the difference, localize its cause, qualify the structural change, and relay only what the evidence supports.

The purpose of structural relay is not to maximize the number of changes. It is to make the next method-learning cycle more capable while retaining the ability to falsify, revise and retire the structures on which it depends.

Further reading: [IBMT-010](../papers/IBMT-010-From-Method-Transfer-to-Growing-Method-Intelligence.md), [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md), [Open residuals and relay](../research/OPEN-RESIDUALS-AND-RELAY.md). Research documents and figure paths are planned repository references pending release integration.
