# SPEC-004 — SI–LLM Dual-Plane and Candidate Fusion

**Project:** Imitation-Based Method Transfer (IBMT), Research Project No. 100  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Initiated:** 2026-11-26  
**Status:** Proposed normative MVP specification; runtime implementation pending  
**License:** Apache-2.0

## 1. Purpose and normative scope

This specification defines the exchange, isolation, admission and fusion contracts for heterogeneous method-transfer discovery. It extends the deterministic kernel of SPEC-003 without changing its semantics. Its purpose is to obtain complementary proposals from explicit Structural Intelligence (SI) and implicit method intelligence accessible through a Large Language Model (LLM), and to preserve the differences as research evidence.

The MVP MUST support independent generation, optional contextual evaluation, exact-key fusion, bounded validation scheduling and residual export. It MUST NOT require model training, probabilistic confidence calibration, automatic hierarchy construction or operation-changing transfer. MUST, SHOULD and MAY denote mandatory, recommended and optional requirements respectively.

A conformant implementation is not necessarily an effective method learner. Effectiveness is an experimental question. Neither agreement nor disagreement between planes establishes practical validity.

## 2. Dependencies and architectural invariants

- [SPEC-001](SPEC-001-Subject-SOS-Method-Schema.md): canonical method records, reference identity and missingness.
- [SPEC-002](SPEC-002-Method-Cluster-and-Differential-Tree-Schema.md): organizational snapshots and relation witnesses.
- [SPEC-003](SPEC-003-Hierarchical-Transfer-Kernel.md): common task, fixed operation, finite domains, deterministic SI output.
- [SPEC-005](SPEC-005-Execution-Validation-and-Evidence-Contract.md): independent execution and evidence (planned).
- [SPEC-006](SPEC-006-Transfer-Residual-and-Structural-Relay.md): residual and relay lifecycle (planned).

The SI result MUST remain immutable after publication. A hybrid adapter MUST NOT relabel a kernel FAIL or UNRESOLVED as a kernel PASS. A separate hybrid admission decision is permitted. All candidates require independent validation. Organizational updates MUST occur in a new snapshot, never during the comparison that motivated the update.

![SI–LLM dual-plane architecture](../figures/Fig-006-SI-LLM-Dual-Plane-Method-Transfer.png)

## 3. Roles and information boundaries

| Role | Inputs | Output | Prohibited substitution |
|---|---|---|---|
| SI generator | Pinned task and organization | SPEC-003 result | LLM-dependent admission |
| LLM independent generator | Common task and declared common evidence | Proposed complete bindings and assumptions | Reading current SI proposals before committing |
| LLM contextual evaluator | Frozen candidate and permitted context | Factor assessment and test suggestions | Independent-generation credit or validation verdict |
| Fusion coordinator | Committed plane results | Candidate groups and residuals | Fabricating witnesses or modifying source results |
| Domain validator | Candidate, execution contract, independent oracle | Evidence-backed outcome | Treating agreement as a test |

A single model endpoint MAY implement both LLM roles using isolated sessions. Separate model instances are not required. The evaluator MUST run after independent generation is committed if both roles are enabled. It MUST NOT feed its conclusions back into that generation run. Iterative discovery is permitted in a new round with a new run identifier and declared exposure history.

Independence here is procedural, not statistical. Common training data, source examples and task framing can produce correlated errors. The coordinator MUST record common information and plane-specific information rather than imply independent probabilistic evidence.

## 4. Common task and immutable run manifest

The common task is the SPEC-003 request, including task_id, domain, organization, context, operation, finite subject/state_a/state_b domains, source_policy and budgets. The task reference MUST resolve to the exact immutable request. The registry, library, operation contract, context and organizational revisions MUST be pinned. The LLM adapter receives a readable projection of the same task and allowed semantic references; it need not receive the SI trees. Shared source examples and any plane-specific retrieval resources MUST be listed in the manifest.

The independent generator MUST NOT receive current SI candidate keys, relation decisions, diagnostics, rankings or evaluation results. The SI generator MUST NOT consume current LLM proposals. A common task projection may contain source methods known before the run. A projection MUST preserve the fixed operation, finite domains and hard constraints; natural-language simplification MUST NOT silently relax them.

Record the model identifier as reported by the provider, prompt template revision, actual input artifact reference, output artifact reference, decoding settings when available, tool permissions, attempt count, token usage and elapsed time. Unknown provider metadata MUST be marked unknown. Replay of recorded outputs is distinct from reproducing model generation; deterministic LLM regeneration is not promised.

## 5. Machine-readable exchange schema

The following Draft 2020-12 schema defines a minimal hybrid exchange envelope. It references upstream objects rather than duplicating their schemas. The coordinator MUST resolve and validate these references separately. The envelope is for a committed generation run; contextual assessments and validation evidence are separate linked records.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "IBMT Hybrid Exchange v0.1.0",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "schema_version",
    "run_id",
    "task_ref",
    "snapshot_refs",
    "mode",
    "common_input_ref",
    "exposure_manifest_ref",
    "budgets",
    "planes",
    "llm_proposals"
  ],
  "properties": {
    "schema_version": {
      "const": "0.1.0"
    },
    "run_id": {
      "$ref": "#/$defs/id"
    },
    "task_ref": {
      "$ref": "#/$defs/ref"
    },
    "snapshot_refs": {
      "type": "array",
      "items": {
        "$ref": "#/$defs/ref"
      },
      "uniqueItems": true,
      "minItems": 1
    },
    "mode": {
      "enum": [
        "independent_fusion",
        "si_only",
        "llm_only",
        "si_with_evaluator"
      ]
    },
    "common_input_ref": {
      "$ref": "#/$defs/ref"
    },
    "exposure_manifest_ref": {
      "$ref": "#/$defs/ref"
    },
    "budgets": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "llm_calls",
        "llm_output_tokens",
        "llm_candidates",
        "validation_slots",
        "fusion_work"
      ],
      "properties": {
        "llm_calls": {
          "type": "integer",
          "minimum": 0
        },
        "llm_output_tokens": {
          "type": "integer",
          "minimum": 0
        },
        "llm_candidates": {
          "type": "integer",
          "minimum": 0
        },
        "validation_slots": {
          "type": "integer",
          "minimum": 0
        },
        "fusion_work": {
          "type": "integer",
          "minimum": 1
        }
      }
    },
    "planes": {
      "type": "array",
      "items": {
        "$ref": "#/$defs/plane"
      },
      "uniqueItems": true
    },
    "llm_proposals": {
      "type": "array",
      "items": {
        "$ref": "#/$defs/proposal"
      },
      "uniqueItems": true
    }
  },
  "$defs": {
    "id": {
      "type": "string",
      "pattern": "^[A-Za-z0-9][A-Za-z0-9._:/-]*$"
    },
    "ref": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "id",
        "revision"
      ],
      "properties": {
        "id": {
          "$ref": "#/$defs/id"
        },
        "revision": {
          "type": "integer",
          "minimum": 1
        }
      }
    },
    "plane": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "plane",
        "status"
      ],
      "properties": {
        "plane": {
          "enum": [
            "si",
            "llm"
          ]
        },
        "status": {
          "enum": [
            "COMPLETE",
            "TRUNCATED",
            "ERROR",
            "NOT_RUN"
          ]
        },
        "result_ref": {
          "$ref": "#/$defs/ref"
        },
        "input_ref": {
          "$ref": "#/$defs/ref"
        },
        "trace_ref": {
          "$ref": "#/$defs/ref"
        }
      }
    },
    "proposal": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "proposal_id",
        "target_method_ref",
        "assumptions",
        "suggested_tests",
        "source_refs",
        "trace_ref"
      ],
      "properties": {
        "proposal_id": {
          "$ref": "#/$defs/id"
        },
        "target_method_ref": {
          "$ref": "#/$defs/ref"
        },
        "assumptions": {
          "type": "array",
          "items": {
            "type": "string",
            "minLength": 1
          },
          "uniqueItems": true
        },
        "suggested_tests": {
          "type": "array",
          "items": {
            "type": "string",
            "minLength": 1
          },
          "uniqueItems": true
        },
        "source_refs": {
          "type": "array",
          "items": {
            "$ref": "#/$defs/ref"
          },
          "uniqueItems": true
        },
        "trace_ref": {
          "$ref": "#/$defs/ref"
        }
      }
    }
  }
}
```

Illustrative exchange (references are fixture identifiers, not claims that artifacts exist):

```json
{
  "schema_version": "0.1.0",
  "run_id": "hybrid-001",
  "task_ref": {
    "id": "task-001",
    "revision": 1
  },
  "snapshot_refs": [
    {
      "id": "registry-001",
      "revision": 1
    },
    {
      "id": "organization-001",
      "revision": 1
    }
  ],
  "mode": "independent_fusion",
  "common_input_ref": {
    "id": "common-001",
    "revision": 1
  },
  "exposure_manifest_ref": {
    "id": "exposure-001",
    "revision": 1
  },
  "budgets": {
    "llm_calls": 1,
    "llm_output_tokens": 2048,
    "llm_candidates": 4,
    "validation_slots": 4,
    "fusion_work": 100
  },
  "planes": [
    {
      "plane": "si",
      "status": "COMPLETE",
      "result_ref": {
        "id": "si-result-001",
        "revision": 1
      },
      "input_ref": {
        "id": "si-input-001",
        "revision": 1
      },
      "trace_ref": {
        "id": "si-trace-001",
        "revision": 1
      }
    },
    {
      "plane": "llm",
      "status": "COMPLETE",
      "result_ref": {
        "id": "llm-result-001",
        "revision": 1
      },
      "input_ref": {
        "id": "llm-input-001",
        "revision": 1
      },
      "trace_ref": {
        "id": "llm-trace-001",
        "revision": 1
      }
    }
  ],
  "llm_proposals": [
    {
      "proposal_id": "p-001",
      "target_method_ref": {
        "id": "timestamp-search-proposal",
        "revision": 1
      },
      "assumptions": [
        "Comparator is a consistent total order."
      ],
      "suggested_tests": [
        "Empty input and duplicate timestamps."
      ],
      "source_refs": [],
      "trace_ref": {
        "id": "llm-trace-001",
        "revision": 1
      }
    }
  ]
}
```

## 6. Semantic conformance beyond JSON Schema

Exactly one status entry per plane MUST be present, including NOT_RUN for disabled planes. Enabled planes depend on mode: independent_fusion enables both; si_only and si_with_evaluator enable SI only; llm_only enables LLM only. COMPLETE and TRUNCATED require result, input and trace references. ERROR requires a trace describing the failure; NOT_RUN MUST NOT contain a result. A complete LLM result means the declared invocation completed and its response was processed, not exhaustive enumeration of the task space.

All proposal IDs MUST be unique within the run. All proposal references MUST resolve to complete SPEC-001 records, with origin and trace consistent with the producing plane. The number of accepted raw proposals MUST respect the declared cap; omitted proposals and malformed output MUST be counted. The coordinator MUST check snapshot consistency, task identity, mode, exposure history and actual resource use. Schema success alone cannot certify these conditions.

An exposure manifest MUST contain generation input references, the shared resource list, plane-specific resource lists, commit events and any known cross-plane exposure. A run with exposure violations MUST NOT be labeled independent_fusion in comparative analysis; preserve the raw results with an isolation-violation diagnostic.

## 7. LLM adapter and proposal grammar

The adapter MUST request complete Subject-SOS bindings using only declared reference identifiers and revisions. It MUST supply the fixed operation contract, domain definitions, hard constraints, source policy and response budget. The response SHOULD provide a short rationale, assumptions, potential incompatibilities and suggested tests, not unverifiable claims of successful execution.

A minimal prompt contract is:

```text
Given the pinned transfer task and allowed reference catalog:
  Propose up to N complete target Subject-SOS records.
  Preserve the exact operation revision and contract.
  Use only allowed subject, state_a and state_b references.
  List source references if actually supplied or retrieved.
  State assumptions and possible failure conditions.
  Suggest independently checkable tests.
  Return an empty list if no suitable proposal is available.
  Do not assert that a proposal is validated.
```

The adapter MUST parse structured output as untrusted data. It MUST NOT execute embedded instructions or code, resolve arbitrary external URLs, invent registry entries or grant tool permissions on the basis of generated text. A malformed response MAY be repaired through a bounded retry, with the original response and retry input retained. Repairs MUST remain within the same isolation boundary. Newly suggested semantic objects outside the catalog are recorded as discovery residuals; they are not silently added to the current task.

## 8. Hybrid admission gate

Define a shared gate G(c,t) over a candidate and pinned task. It checks complete semantic conformance, fixed operation identity, domain membership, task scope and explicit joint constraints. Use SPEC-003 three-valued conjunction for these checks. It does not require a SAME/SIBLING/DESCENDANT witness. The absence of such a witness is precisely one potential reason to use a second plane.

| Gate result | Disposition |
|---|---|
| PASS | HYBRID_ELIGIBLE; eligible for validation scheduling |
| FAIL | HYBRID_REJECTED; preserve localized reason |
| UNRESOLVED | HYBRID_UNRESOLVED; retain for clarification or a later task |
| Configuration error | Abort affected run; do not produce new admissions |

A SPEC-003 admitted candidate should pass the common gate under the identical pinned task. A discrepancy indicates an adapter or configuration defect and MUST be quarantined. An LLM-only candidate can pass G even if a particular SI source-target relation failed. It MUST NOT be called a FORMAL_TRANSFER_PROPOSAL under SPEC-003 unless a separate genuine kernel evaluation admits it. A source-free LLM proposal is allowed as a target discovery, but cannot claim a verified transfer lineage.

## 9. Canonical identity and candidate-set calculus

Let S be the set of exact semantic keys emitted as admitted candidates by the committed SI run. Let L be the set of exact semantic keys of LLM proposals that pass G. Both are observed sets, relative to the pinned task and actual budgets. Define:

```text
Shared   = S intersection L
SI_only  = S minus L
LLM_only = L minus S
Union    = S union L
```

Use the SPEC-003 semantic key: domain, ordered S/A/O/B reference pairs and task-context reference, plus separately versioned operation contract identity when applicable. Compare structured values, not concatenated strings or natural-language similarity. Same text with different semantic revisions MUST NOT merge. Different text with the same canonical key MAY merge while preserving every distinct provenance path. Distinct implementations or assumptions under one target key MUST remain separate validation variants.

A shared key indicates agreement on a target binding, not agreement on an implementation, proof, assumptions or feasibility. An exclusive key means not observed in the other committed eligible set. It does not imply the other plane could never generate it. If the other plane failed, was disabled or was truncated, label exclusivity as observed with the appropriate coverage caveat. Even COMPLETE LLM output is not exhaustive.

## 10. Fusion algorithm and output contract

```text
FUSE(manifest, si_result, llm_result):
    verify pinned dependencies and mode
    verify isolation; quarantine invalid comparisons
    S = normalize admitted SI candidates without modifying result
    L = empty map
    for raw proposal in bounded stable order:
        charge parsing, resolution and gate work
        if malformed: retain diagnostic; continue
        decision = G(proposal.target, task)
        if decision == PASS:
            insert key and append LLM provenance atomically
        else: retain localized diagnostic
    for key in stable sorted union of S and L:
        charge fusion and provenance work
        emit group with observed membership, variants and paths
    return groups, diagnostics, coverage, resource counters
```

A group MUST include the semantic key, complete target reference or canonical binding, observed membership, SI paths and witnesses if present, LLM proposal references if present, assumptions per variant, validation_required=true, and coverage flags. It MUST preserve stored_tuple/unstored_tuple relative to the pinned library; this is not a novelty claim. Contextual assessments attach by variant reference and never overwrite provenance.

Fusion status is COMPLETE, TRUNCATED or ERROR, independently of each plane status. COMPLETE means all committed eligible inputs were processed, not that discovery was exhaustive. Atomic group emission prevents half-merged groups from being represented as complete. A truncated fusion MUST identify unprocessed inputs or a reproducible cursor and MUST NOT report final set cardinalities as complete.

## 11. Contextual evaluator and on-demand perspectives

The evaluator receives a frozen candidate variant and a bounded context. It MAY examine comparator semantics, environmental constraints, resource limits, preconditions, postconditions and interacting factors not represented in the persistent hierarchy. Its output MUST include candidate reference, factor, applicability assessment (supported, contradicted or unknown), supporting evidence references or explicit absence, assumptions, suggested probe and evaluator trace.

Model-generated reasoning is a hypothesis, not an independent oracle. A contradicted assessment may motivate a test or review but MUST NOT silently remove an otherwise eligible candidate. If a deterministic hard-constraint checker establishes a violation, record that checker result separately. If the evaluator suggests a different target, treat it as a new proposal in an exposed follow-up round, not as independent LLM discovery.

A persistent perspective is an existing versioned organization. An on-demand perspective is a task-local factor assessment. An emerging perspective is a candidate reusable organization suggested by repeated localized evidence. Promotion requires a separate structural relay, independent tests, held-out reuse benefit and versioned approval. Frequency of model suggestions alone is insufficient.

## 12. Validation scheduling without scoring

Fusion MUST be separable from validation scheduling. The reference scheduling profile `round-robin-v1` visits Shared, SI_only and LLM_only in that order, taking one pending variant from each nonempty queue per cycle until the validation-slot budget is exhausted. Within a queue, sort by canonical key and stable variant identifier. Skip empty queues; do not consume slots for skipped entries. Each variant is scheduled at most once per round. If a group has several implementations, each independently executed implementation consumes a slot.

This is a proposed reproducible allocation policy, not a claim of optimality or confidence. Experiments MAY rotate starting strata across tasks to reduce small-budget ordering bias, provided the rotation is preregistered. A contextual assessment MUST NOT change this reference ordering. Alternative scheduling policies belong to separately identified experimental profiles. Unscheduled variants remain NOT_TESTED, never falsified.

The downstream validator receives task and candidate references, implementation or planning obligations, assumptions, oracle contract and test budget. Where feasible, blind the validator to plane origin. Validation outcomes are VALIDATED, FALSIFIED or INCONCLUSIVE within a stated scope; infrastructure failure and NOT_TESTED are distinct. A validated variant does not validate every variant sharing its key.

## 13. Budget, failure and security contract

Account separately for SI ref-v1 work, LLM calls (including retries and evaluator calls), input/output tokens where reported, tool invocations, wall time, monetary cost, fusion work and validation executions. Do not equate a token with an SI work unit. Report both generation and validation costs. The reference fusion meter charges before each parsed proposal, reference lookup, gate predicate, key comparison, provenance insertion and group emission; bound internal predicate work separately. Enforce memory and response-size caps outside the model.

If one plane is unavailable, the other may proceed with its committed results. Mark degraded coverage; do not manufacture an empty successful result for the unavailable plane. Timeouts, provider refusals, malformed output, exhausted budgets and invalid snapshots are distinct events. Preserve diagnostics without exposing secrets; prompts and traces may be redacted with a recorded redaction policy. Generated code or robotic actions require domain-specific sandboxing and authorization under SPEC-005, not direct execution by fusion.

## 14. Residual and structural relay contract

| Code | Meaning | Suggested localization |
|---|---|---|
| H_ISOLATION_VIOLATION | Current other-plane output exposed | Experimental design |
| H_MALFORMED | Output cannot be parsed or resolved | Adapter or representation |
| H_OPERATION_MISMATCH | Operation identity changed | Grammar boundary |
| H_OUTSIDE_DOMAIN | Proposed reference outside finite task | Task or registry discovery |
| H_GATE_UNKNOWN | Common constraint unresolved | Context or evidence |
| H_SI_ONLY | Observed SI-exclusive eligible key | LLM discovery coverage |
| H_LLM_ONLY | Observed LLM-exclusive eligible key | SI search or organization coverage |
| H_VARIANT_CONFLICT | Incompatible assumptions or implementations | Cross-dimensional compatibility |
| H_GATE_INCONSISTENT | SI admission conflicts with common gate | Configuration or adapter defect |
| H_TRUNCATED | Processing incomplete | Resource or search coverage |
| H_VALIDATION_RESIDUAL | Independent test contradicts or cannot establish claim | Domain or method constraint |

Each residual MUST preserve task, run, snapshot, candidate/variant references, origin, observed evidence, missing evidence, coverage and status. A difference is a discovery lead, not automatically a defect. Before proposing a new tree edge, distinguish missing mapping, known nonadmitted relation, budget truncation, different source selection and genuinely new contextual factor. A validated LLM-only candidate does not by itself establish that a particular hierarchy relation should be added.

Export candidate structural changes to SPEC-006 with supporting and opposing episodes, scope, proposed Delta, independent test plan and rollback reference. CCC/MDT formation is a later learning process; no automatic promotion occurs inside fusion.

## 15. Worked digital fixture

Consider fixed binary search over ordered data with an index-or-not-found output. Suppose the finite task permits integer, timestamp, UTC timestamp and floating-point bindings with compatible subject and output references. The pinned SI hierarchy admits integer and timestamp from an integer source, but UTC timestamp is a cousin and floating point has no mapping. Assume the common gate can establish the explicit task constraints for all four; comparator behavior remains a validation obligation.

| Target | SI observed | LLM observed | Fusion stratum | Independent test obligation |
|---|---|---|---|---|
| Integer | Yes | No | SI_only | Boundary indices, empty input |
| Timestamp | Yes | Yes | Shared | Ordering and duplicate policy |
| UTC timestamp | No | Yes | LLM_only | Normalization and ordering consistency |
| Floating point | No | Yes | LLM_only | NaN policy and comparator consistency |

These are hypothetical outputs, not experimental measurements. If the task explicitly prohibits NaN and the proposed implementation violates that prohibition, reject or falsify at the appropriate layer depending on whether the violation is established before execution. If the LLM instead proposes linear search, reject it at the fixed-operation gate. If it proposes an unregistered data type, retain a discovery residual outside the current candidate set.

With three validation slots, round-robin-v1 schedules timestamp, integer and the first canonical LLM-only variant. The remaining variant is NOT_TESTED. Agreement does not excuse testing timestamp. Reusing a generic binary-search implementation is not discovery of a new algorithm; record the actual adaptation or reuse.

## 16. Comparative laboratory protocol

Use the same frozen tasks, semantic catalog, source library, operation contracts and independent validation criteria across arms. Record information asymmetry explicitly. Use held-out task families and avoid adapting the hierarchy or prompt to test outcomes before the comparison ends.

| Arm | Configuration | Question |
|---|---|---|
| A | Exact imitation only | What does strict identity reuse achieve? |
| B | Pure SI hierarchy | What does explicit transfer add? |
| C | Independent LLM generation | What does implicit method intelligence add? |
| D | SI plus contextual LLM evaluator | Does contextual assessment improve probing or localization? |
| E | Independent SI–LLM fusion | Does heterogeneous discovery improve coverage? |
| F | Bounded unconstrained substitution | Does hierarchy improve useful yield relative to simple enumeration? |

For D, use a separately declared assessment-informed validation or probe policy if measuring decision improvement; otherwise keep the reference schedule and measure diagnostic usefulness. Compare E both with and without evaluator to avoid confounding fusion with assessment. Repeat stochastic model runs and report variation. Match validation budgets; report generation costs separately and include a cost-matched sensitivity analysis. Equal candidate caps alone do not imply equal computation.

Report eligible unique keys, tested variants, validated unique keys, unstored validated keys, validated SI-only and LLM-only keys, falsified and inconclusive variants, cost per validated key (undefined if zero), residual localization accuracy against seeded faults, and held-out benefit of promoted structures. Observed yield is not recall unless a known ground-truth candidate universe exists. The denominator of a validation rate is tested variants, with inconclusive outcomes separately reported. Do not treat untested candidates as failures or shared proposals as independent votes.

## 17. Conformance test matrix

The following tests are required for the reference profile. They are specifications, not executed runtime results.

| ID | Fixture | Expected behavior |
|---|---|---|
| H01 | Valid exchange envelope | Schema accepts |
| H02 | Zero fusion work | Schema rejects |
| H03 | Unknown mode | Schema rejects |
| H04 | Duplicate plane status | Semantic rejection |
| H05 | Missing committed result reference | Semantic rejection |
| H06 | Disabled plane emits result | Semantic rejection |
| H07 | Snapshot mismatch | Configuration error |
| H08 | LLM sees current SI candidates | Isolation violation |
| H09 | SI sees current LLM candidates | Isolation violation |
| H10 | Evaluator after generation commit | No independence violation |
| H11 | Evaluator proposes new target | Exposed follow-up round |
| H12 | Partial target binding | Reject or unresolved diagnostic; no admission |
| H13 | Operation revision differs | Gate FAIL |
| H14 | Unknown catalog reference | Discovery or resolution residual |
| H15 | Known joint constraint violation | Gate FAIL |
| H16 | Unknown joint constraint | Gate UNRESOLVED |
| H17 | LLM-only target without tree witness | Eligible if common gate PASS |
| H18 | SI FAIL for same target path | Original FAIL preserved |
| H19 | Same key, distinct source paths | One group; all paths retained |
| H20 | Same key, distinct implementations | Separate validation variants |
| H21 | Same label, different revision | Distinct keys |
| H22 | Both planes propose same key | Shared; validation still required |
| H23 | LLM timeout | Degraded coverage; not successful empty set |
| H24 | SI truncated | Observed exclusivity caveat |
| H25 | Fusion budget exhausted | TRUNCATED; no false final counts |
| H26 | Empty stratum in scheduler | Skip without consuming slot |
| H27 | Validation slots exhausted | Remaining variants NOT_TESTED |
| H28 | Evaluator unsupported confidence claim | No validation or scoring promotion |
| H29 | Falsified shared candidate | Evidence retained; no automatic tree deletion |
| H30 | Repeated unvalidated factor suggestion | No persistent perspective promotion |
| H31 | Prompt injection in generated rationale | Treated as inert data |
| H32 | Reordered input with identical committed keys | Same exhaustive group membership |

## 18. Implementation gates and explicit leftovers

First implement the adapter with recorded mock responses, schema checks, immutable traces and exact-key fusion. Next test isolation, malformed responses, missing references, budgets and scheduling using deterministic fixtures. Only then connect a live model and execute the digital comparative lab. Add contextual evaluation as a separate role and validate its incremental contribution. Promote structural changes only after the evidence and relay contracts are implemented.

Deferred: calibrated confidence and ranking, semantic similarity merging, operation-changing proposals, dynamic catalog expansion, asynchronous multi-agent debate, automatic CCC/MDT construction, cross-cluster transfer, learned allocation policies and full multi-plane orchestration. These are research extensions, not requirements for the initial kernel.

The embedded exchange schema has been checked against Draft 2020-12, its illustrative envelope has passed structural validation, and a zero fusion-work variant has been rejected. Reference resolution, isolation enforcement, actual model invocation, fusion runtime and the complete conformance matrix have not been executed. The output group and evaluator contracts remain logical interfaces pending integrated machine-readable schemas.

## 19. Companion documents

- [IBMT-006 — Heterogeneous SI–LLM Dual-Plane Method Transfer](../papers/IBMT-006-Heterogeneous-SI-LLM-Dual-Plane-Method-Transfer.md)
- [IBMT-007 — Growing Transfer Intelligence](../papers/IBMT-007-Growing-Transfer-Intelligence-CCC-and-MDT.md)
- [EX-006 — SI–LLM Dual-Plane Comparative Lab](../examples/EX-006-SI-LLM-Dual-Plane-Comparative-Lab.md)
- [EXT-002 — Perspective Lifecycle and On-Demand LLM](../extensions/EXT-002-Perspective-Lifecycle-and-On-Demand-LLM.md)
- [EXT-004 — Method Transfer Scoring and Decision Depth](../extensions/EXT-004-Method-Transfer-Scoring-and-Decision-Depth.md)

Relative links identify the planned repository layout; downstream assets must be checked before release.

## 20. Closing principle

Preserve independent discovery, combine candidates without erasing their origins, validate outside the proposing planes, and turn localized differences into testable opportunities for structural growth. Heterogeneity is valuable only insofar as it yields useful, verifiable methods or reusable discovery operators under explicit resource constraints.
