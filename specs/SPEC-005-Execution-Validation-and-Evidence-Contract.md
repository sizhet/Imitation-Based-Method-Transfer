# SPEC-005 — Execution, Validation and Evidence Contract

**Project:** IBMT — Imitation-Based Method Transfer  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** 0.1.0  
**Status:** Proposed MVP specification; runtime conformance pending  
**Research Project:** No. 100  
**License:** Apache-2.0

## 1. Purpose and normative scope

This specification closes the gap between structural proposal generation and evidence-governed method learning. A formal SI transfer proposal or a hybrid-eligible proposal is a hypothesis about a target method. Neither admission nor agreement between generators establishes that the method works.

The contract separates implementation, execution, observation, adjudication, archival and promotion. It supports positive learning from successful transfers and negative learning from localized counterexamples. MUST and MUST NOT denote mandatory requirements for this proposed profile; SHOULD denotes a recommended default; MAY denotes optional behavior.

The first implementation target is a bounded digital laboratory. No physical actuation, unrestricted code execution, universal oracle or automatic method promotion is required.

## 2. Dependencies and invariants

- [SPEC-001](SPEC-001-Subject-SOS-Method-Schema.md) supplies native method records and versioned semantic references.
- [SPEC-002](SPEC-002-Method-Cluster-and-Differential-Tree-Schema.md) supplies immutable organizational snapshots and relation witnesses.
- [SPEC-003](SPEC-003-Hierarchical-Transfer-Kernel.md) supplies formal SI proposals and search accounting.
- [SPEC-004](SPEC-004-SI-LLM-Dual-Plane-and-Candidate-Fusion.md) supplies hybrid groups, variant identities, provenance and validation scheduling.
- SPEC-006 will consume evidence and localized residuals for structural relay.

The original admission verdict MUST remain immutable. A validation failure does not retroactively change a correctly computed hierarchical relation. Conversely, validation success does not establish a missing tree relation. Changes to knowledge, trees or operation contracts require a new versioned snapshot.

A candidate group is not an implementation. Distinct implementation variants, assumptions and execution environments MUST remain distinguishable even when their semantic target key is identical.

## 3. Validation subject and claim scope

The unit of validation is a claim about a specific variant under a declared context, not an unrestricted method name.

```text
ValidationClaim = (
    target_semantic_key, variant_ref, implementation_ref,
    operation_contract_ref, context_ref, preconditions,
    required_postconditions, validation_scope, plan_ref
)
```

The semantic key MUST be inherited from SPEC-003/004 rather than reconstructed from prose. Implementation references MUST identify immutable artifacts, including configuration and dependencies. A change in comparator, algorithm, assumptions or relevant environment creates a new validation subject. The claim MUST distinguish functional correctness, resource requirements and any additional properties. Passing a functional suite does not establish an asymptotic complexity claim.

A validation scope MUST state whether it concerns a finite test suite, exhaustive finite domain, formal theorem, statistical population or bounded physical protocol. The initial MVP supports finite deterministic suites and optionally exhaustive finite domains. Other scopes require a separately specified plugin and adjudication contract.

## 4. Roles and trust boundaries

| Role | Responsibility | Prohibited substitution |
|---|---|---|
| Coordinator | Freeze task, variant, plan and budgets | Declare success without evidence |
| Implementer | Bind proposal to executable artifact | Modify the frozen acceptance criteria |
| Executor | Run artifact in controlled environment | Self-certify correctness |
| Oracle | Determine expected observations | Use candidate output as its own reference |
| Adjudicator | Apply frozen verdict rules | Substitute model confidence for evidence |
| Archivist | Preserve artifacts, results and provenance | Rewrite historical evidence |
| Relay consumer | Propose subsequent structural changes | Automatically promote every successful run |

Roles may be implemented by the same software process in a small laboratory, but their inputs and responsibilities MUST be logically separated. Independence means the acceptance criterion is not derived solely from the candidate's assertion or output. It does not imply statistical independence or absence of shared implementation errors. A human or LLM may suggest tests; suggestions are not oracle evidence until independently established.

## 5. Domain plugin contract

```text
DomainPlugin:
    prepare(claim, artifact, environment) -> PreparationResult
    check_preconditions(case, claim) -> PASS | FAIL | UNKNOWN
    execute(prepared_artifact, case, limits) -> Observation
    oracle(case, frozen_contract) -> ExpectedObservation | UNKNOWN
    compare(observation, expected, criterion) -> CaseDecision
    localize(observation, decision) -> Residual[]
```

The plugin MUST expose its identity, version, supported scope, capabilities and resource units. Unsupported capabilities MUST be reported explicitly. The coordinator MUST NOT infer that an unavailable oracle means the proposal is false.

For computation, the plugin can execute a pure function and compare against a simple reference implementation. For AI Coding, it can build an immutable revision and run independent tests. For formal reasoning, it can invoke a proof checker against the exact theorem and assumptions. For robotics, it requires a separate safety envelope, calibrated observations, authorized actuation and stopping criteria; simulation evidence MUST NOT be silently promoted to physical-world evidence.

![Method learning closure and domain plugins](../figures/Fig-008-Method-Learning-Closure-and-Domain-Plugins.png)

## 6. Lifecycle and decision vocabulary

```mermaid
flowchart TD
    A[Admitted proposal variant] --> B[Freeze validation plan]
    B --> C[Prepare implementation]
    C --> D[Execute bounded cases]
    D --> E[Independent oracle and adjudication]
    E --> F[Validated within scope]
    E --> G[Falsified within scope]
    E --> H[Inconclusive]
    F --> I[Evidence archive]
    G --> I
    H --> I
    C --> J[Blocked or not tested]
    J --> I
    I --> K[SPEC-006 relay]
```

Lifecycle and verdict are separate. A scheduled variant can remain NOT_TESTED. A started run can be interrupted yet contain a decisive counterexample. Execution status describes what happened; verdict describes what the evidence supports.

| Verdict | Meaning |
|---|---|
| VALIDATED | All required criteria for the frozen scope satisfied |
| FALSIFIED | At least one admissible, independently established counterexample to a required claim |
| INCONCLUSIVE | Attempted validation without sufficient trustworthy evidence for either conclusion |
| NOT_TESTED | No validation case executed; preparation or scheduling may have occurred |

VALIDATED is scope-bound. A FALSIFIED implementation variant does not by itself falsify every implementation of its semantic target. An operation contract violation may implicate the proposed method, the implementation or the environment; localization MUST retain uncertainty when attribution is not established.

## 7. Frozen validation plan

Before execution, commit a plan containing:

- task, candidate group, variant and implementation references;
- operation contract, context, environment and plugin versions;
- scope, required criteria and case manifest, including case roles;
- oracle identity and version, comparison rule and tolerance if relevant;
- execution limits, stopping rule, repetition policy and evidence retention policy;
- plan author, freeze time and any permitted adaptation rules.

Cases SHOULD include ordinary, boundary and adversarial inputs within the contract. Out-of-domain inputs MAY be tested as diagnostic probes but MUST NOT falsify a claim restricted to valid inputs unless rejection behavior is itself required. Required tests and optional probes MUST be distinguished before execution.

Development tests may guide implementation. Held-out evaluation cases MUST be isolated from implementation and operator-learning decisions until the relevant comparison is complete. Any adaptive plan creates a new revision and MUST retain the previous result. The system MUST NOT remove failed required cases to manufacture a pass.

## 8. Machine-readable evidence envelope

The following JSON Schema Draft 2020-12 defines the minimal terminal attempt envelope. References are opaque strings resolved by the coordinator against pinned registries. The schema is not a substitute for semantic adjudication. Full case manifests, observations and artifacts are referenced rather than duplicated.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "IBMT Validation Attempt v0.1.0",
  "type": "object",
  "additionalProperties": false,
  "required": ["attempt_id", "task_ref", "variant_ref", "implementation_ref", "plan_ref", "environment_ref", "plugin_ref", "scope", "execution_status", "verdict", "cases", "budget", "residual_refs"],
  "properties": {
    "attempt_id": {"$ref": "#/$defs/ref"},
    "task_ref": {"$ref": "#/$defs/ref"},
    "variant_ref": {"$ref": "#/$defs/ref"},
    "implementation_ref": {"$ref": "#/$defs/ref"},
    "plan_ref": {"$ref": "#/$defs/ref"},
    "environment_ref": {"$ref": "#/$defs/ref"},
    "plugin_ref": {"$ref": "#/$defs/ref"},
    "scope": {"enum": ["finite_suite", "exhaustive_finite_domain", "plugin_defined"]},
    "execution_status": {"enum": ["completed", "interrupted", "blocked", "not_started"]},
    "verdict": {"enum": ["VALIDATED", "FALSIFIED", "INCONCLUSIVE", "NOT_TESTED"]},
    "cases": {"type": "array", "items": {"$ref": "#/$defs/case"}},
    "budget": {
      "type": "object", "additionalProperties": false,
      "required": ["case_limit", "cases_started", "wall_ms_limit", "wall_ms_observed"],
      "properties": {
        "case_limit": {"type": "integer", "minimum": 1},
        "cases_started": {"type": "integer", "minimum": 0},
        "wall_ms_limit": {"type": "integer", "minimum": 1},
        "wall_ms_observed": {"type": "integer", "minimum": 0}
      }
    },
    "residual_refs": {"type": "array", "uniqueItems": true, "items": {"$ref": "#/$defs/ref"}}
  },
  "allOf": [
    {"if": {"properties": {"verdict": {"const": "NOT_TESTED"}}}, "then": {"properties": {"cases": {"maxItems": 0}, "budget": {"properties": {"cases_started": {"const": 0}}}}}},
    {"if": {"properties": {"verdict": {"const": "VALIDATED"}}}, "then": {"properties": {"execution_status": {"const": "completed"}, "cases": {"minItems": 1, "contains": {"properties": {"decision": {"const": "PASS"}, "required_case": {"const": true}}}}}}},
    {"if": {"properties": {"verdict": {"const": "FALSIFIED"}}}, "then": {"properties": {"cases": {"contains": {"properties": {"decision": {"const": "COUNTEREXAMPLE"}, "required_case": {"const": true}}}}}}}
  ],
  "$defs": {
    "ref": {"type": "string", "minLength": 1},
    "case": {
      "type": "object", "additionalProperties": false,
      "required": ["case_ref", "required_case", "observation_ref", "decision"],
      "properties": {
        "case_ref": {"$ref": "#/$defs/ref"},
        "required_case": {"type": "boolean"},
        "observation_ref": {"$ref": "#/$defs/ref"},
        "oracle_evidence_ref": {"$ref": "#/$defs/ref"},
        "decision": {"enum": ["PASS", "COUNTEREXAMPLE", "UNRESOLVED", "OUT_OF_SCOPE"]}
      },
      "allOf": [{"if": {"properties": {"decision": {"enum": ["PASS", "COUNTEREXAMPLE"]}}}, "then": {"required": ["oracle_evidence_ref"]}}]
    }
  }
}
```

### Illustrative envelope (synthetic, not an experimental result)

```json
{
  "attempt_id": "attempt:binary-search:001",
  "task_ref": "task:ordered-search@1",
  "variant_ref": "variant:timestamp-search@1",
  "implementation_ref": "artifact:timestamp-comparator@1",
  "plan_ref": "plan:timestamp-suite@1",
  "environment_ref": "env:python-lab@1",
  "plugin_ref": "plugin:ordered-search@1",
  "scope": "finite_suite",
  "execution_status": "completed",
  "verdict": "VALIDATED",
  "cases": [
    {"case_ref": "case:empty@1", "required_case": true, "observation_ref": "obs:001", "oracle_evidence_ref": "oracle:001", "decision": "PASS"}
  ],
  "budget": {"case_limit": 10, "cases_started": 1, "wall_ms_limit": 1000, "wall_ms_observed": 2},
  "residual_refs": []
}
```

The example illustrates a one-case frozen suite only. It makes no claim about binary-search correctness beyond that hypothetical suite. Its reference strings are illustrative, not resolvable repository artifacts.

## 9. Semantic conformance beyond JSON Schema

The coordinator MUST resolve every reference and verify that the task, variant, implementation, plan, environment and plugin belong to the same committed attempt. It MUST check that case identifiers are unique per attempt (repetitions receive distinct execution identifiers in the plan), that required-case flags agree with the manifest, and that observations and oracle evidence bind to the same case and claim. Required coverage is checked against the frozen manifest, not merely the cases returned by the executor.

`cases_started` MUST equal the number of recorded started cases, including interrupted cases. It MUST NOT exceed `case_limit`. Observed wall time may exceed its limit because termination and cleanup have latency; record the overrun and do not conceal it. An interrupted or blocked attempt cannot receive VALIDATED. A completed attempt with missing required cases cannot receive VALIDATED. An empty required suite cannot validate a method. A required out-of-scope case is a plan defect, not a pass.

The schema deliberately cannot prove oracle correctness, artifact integrity, reference resolution or verdict soundness. Those are semantic and operational checks.

## 10. Preparation and execution safety

Preparation resolves dependencies, checks artifact integrity, confirms plugin compatibility and establishes the sandbox. Generated code MUST be treated as untrusted. The digital MVP SHOULD use an isolated process or container with bounded CPU, memory, wall time, output size and filesystem access; network and secrets SHOULD be unavailable by default. No arbitrary shell commands or external writes may be authorized merely by a proposal. An unsafe or unsupported action is blocked and recorded.

The executor MUST record input, output or exception, termination reason, relevant resource use and environment identity. For nondeterministic plugins, record seed and repetition policy where possible; reproducibility limitations MUST remain explicit. A crash, timeout or dependency failure is not automatically a method counterexample. If a frozen claim explicitly requires termination within a bound, a trustworthy in-scope timeout may falsify that bounded claim, subject to reliable measurement and attribution.

## 11. Oracle and comparison contract

An oracle may be a reference implementation, independently specified invariant, exhaustive enumeration, proof checker or qualified measurement procedure. It MUST be identified and versioned. Its own limitations MUST be documented. For numeric comparison, tolerances and NaN behavior MUST be declared before execution. For nonunique valid outputs, compare the required property rather than exact equality to an arbitrary reference output.

Metamorphic checks can expose inconsistencies without a complete oracle; they establish only the property tested. If the oracle disagrees with another credible oracle, record an oracle-conflict residual and do not select the favorable result post hoc. A proof checker validates the theorem actually encoded, not the intended natural-language statement unless their correspondence is established.

## 12. Reference adjudication algorithm

```text
validate(variant, frozen_plan, limits):
    check_semantic_conformance(variant, frozen_plan)
    prepare_or_record_blocker()
    for case in frozen_plan.deterministic_order:
        if budget_exhausted(): record_interruption(); break
        check_case_scope_and_preconditions()
        if case_cannot_be_executed: record_plan_or_preparation_residual(); continue
        charge_case_before_start()
        observation = bounded_execute(case)
        expected = independent_oracle(case)
        decision = adjudicate_case(observation, expected, frozen_criterion)
        persist_observation_and_decision()
        if decisive_required_counterexample and plan.stop_on_counterexample:
            record_early_stop(); break
    if trusted_required_counterexample_exists(): verdict = FALSIFIED
    else if no_cases_started(): verdict = NOT_TESTED
    else if execution_completed and all_required_cases_pass(): verdict = VALIDATED
    else: verdict = INCONCLUSIVE
    persist_attempt_and_residuals()
    return immutable_attempt_ref
```

The counterexample branch takes precedence over incompleteness only when the evidence is trustworthy and within scope. If integrity is compromised, quarantine the affected evidence before adjudication. Optional probes do not silently change the frozen verdict; a credible newly discovered counterexample outside the plan may initiate a new validation plan and review of the previous claim. Configuration errors MUST be recorded separately and MUST NOT become negative method evidence.

## 13. Budget and scheduling contract

SPEC-004 allocates validation slots to implementation variants. One slot authorizes one bounded attempt under a frozen plan; it does not authorize unlimited cases, retries or implementation repairs. Account for implementation work, execution cases, oracle work, wall time, memory and monetary cost separately where measurable. A retry consumes a new attempt or an explicitly preallocated repetition; no silent retries.

Charge case budget before starting execution. Enforce limits in the runtime, not solely in prompts. Preserve partial observations on interruption. Unscheduled variants remain NOT_TESTED. Report coverage, termination reason and unused budget. Generation and validation costs remain separate for fair comparison of SI, LLM and fusion arms.

## 14. Evidence archive and provenance

An evidence package MUST link the source transfer paths, target semantic key, variant, original admission decision, implementation artifact, frozen plan, case manifest, raw observations, oracle evidence, adjudication rule, verdict, budget and residual references. Record artifact digests using a declared algorithm such as SHA-256; a digest establishes byte identity, not truth. Preserve versions and timestamps and avoid destructive edits. Corrections append a superseding record with a reason and affected references.

Evidence may be classified as synthetic fixture, observed execution, formal proof, external observation or human assessment. These categories MUST NOT be conflated. Synthetic examples and model-generated explanations are not empirical execution evidence. Sensitive inputs SHOULD be minimized or redacted with an explicit reproducibility limitation; access controls apply to archived artifacts.

## 15. Residual localization and relay

| Code | Localization target | Typical next action |
|---|---|---|
| E-PREP | Build, dependency or artifact | Repair preparation |
| E-SCOPE | Contract or case scope | Clarify task or revise plan |
| E-IMPL | Implementation defect | Repair variant and retest |
| E-COMPAT | Cross-dimensional compatibility | Investigate missing joint constraint |
| E-ORACLE | Missing or conflicting oracle | Establish independent criterion |
| E-RESOURCE | Budget or environment limitation | Replan bounded attempt |
| E-OBS | Missing or unreliable observation | Improve instrumentation |
| E-STRUCT | Suspected organizational deficiency | Propose tree or perspective revision |
| E-SEC | Safety or permission boundary | Block or redesign execution |

Each residual SHOULD carry claim and evidence references, observed versus expected difference, suspected location, attribution status (suspected or established), suggested probe and open question. Multiple hypotheses may coexist. A successful transfer can also expose a residual: an LLM-only validated candidate may suggest a missing perspective, but does not automatically prove a particular tree edge.

SPEC-006 receives immutable evidence packages and residuals. It may propose CCC/MDT or transfer-operator changes, subject to separate verification and held-out reuse tests. The archive MUST preserve negative and inconclusive evidence, not only successes.

## 16. Worked digital laboratory: ordered search

Take a source method for binary search on sorted integers and a target variant on timestamps. Fix the operation contract: return any index containing the requested key, or NOT_FOUND if absent. Require a total ordering consistent with equality and the input sorting rule. Use a linear scan as an independent reference for existence and verify returned index bounds and equality.

| Case | Expected criterion |
|---|---|
| Empty input | NOT_FOUND |
| Singleton match | Index 0 |
| Singleton miss | NOT_FOUND |
| Duplicate keys | Any matching index |
| First and last elements | Correct matching index |
| Absent interior key | NOT_FOUND |
| Equivalent timestamps with different offsets | Result according to declared normalization and equality |
| Unsorted input | Diagnostic unless rejection is required |
| NaN in floating-point extension | Diagnostic or explicit rejection under declared ordering contract |

Suppose a timestamp comparator sorts by local display text while equality compares UTC instants. A trustworthy in-scope counterexample may falsify that variant. The residual points to comparator compatibility rather than automatically rejecting binary search or the Subject-SOS transfer relation. Repairing the comparator creates a new variant and attempt. If an existing generic binary-search implementation already supports the comparator, record reuse or adaptation rather than claiming discovery of a new algorithm.

These are proposed fixtures and hypothetical outcomes, not measured results.

## 17. Promotion and learning closure

A VALIDATED verdict permits consideration for promotion to a scoped validated method record; it does not compel promotion. The promotion gate MUST check evidence integrity, scope, unresolved material conflicts, semantic identity and the declared library policy. Preserve the exact supported scope and evidence references. A finite-suite pass MUST NOT be described as universal proof. A new context or implementation may require revalidation.

A FALSIFIED variant is retained as negative evidence. An INCONCLUSIVE or NOT_TESTED variant remains an open obligation. Method learning closure is achieved for a bounded attempt when its outcome and evidence are archived and available for future decisions, even if no positive method is learned. Positive knowledge promotion and negative knowledge acquisition are distinct outcomes.

## 18. Comparative measurement

For the six arms in SPEC-004, freeze tasks, validation plans and oracle rules before comparing. Match validation budgets and report generation costs separately. Count attempted variants, completed variants, scoped validated variants, falsified variants, inconclusive variants and not-tested variants. Also report unique validated semantic keys and unstored validated keys relative to the pinned library. Multiple passing variants of one key do not inflate unique-key yield.

Report validated yield per attempted variant and per unit cost, with denominators explicit; undefined ratios remain undefined. Do not call observed yield recall without a known ground-truth universe. Report uncertainty for repeated stochastic runs. To measure growth rather than library size, compare frozen and operator-augmented systems on held-out tasks with comparable source knowledge and budgets. Preserve all failures and avoid selecting only favorable tasks.

## 19. Conformance test matrix

| ID | Fixture | Required result |
|---|---|---|
| V01 | Valid envelope | Schema accepted |
| V02 | Zero case limit | Schema rejected |
| V03 | PASS without oracle reference | Schema rejected |
| V04 | FALSIFIED without counterexample | Schema rejected |
| V05 | NOT_TESTED with case record | Schema rejected |
| V06 | Missing plan reference target | Semantic rejection |
| V07 | Variant belongs to different task | Semantic rejection |
| V08 | Artifact digest mismatch | Quarantine |
| V09 | Duplicate case identity | Semantic rejection |
| V10 | Required flag differs from manifest | Semantic rejection |
| V11 | Missing required case | No VALIDATED verdict |
| V12 | Empty required suite | No VALIDATED verdict |
| V13 | All required cases pass | Scoped VALIDATED |
| V14 | Trusted required counterexample | FALSIFIED |
| V15 | Counterexample then interruption | FALSIFIED if evidence intact |
| V16 | Timeout without termination claim | INCONCLUSIVE absent decisive evidence |
| V17 | Reliable timeout violating explicit bound | FALSIFIED bounded claim |
| V18 | Build failure before cases | NOT_TESTED with blocker |
| V19 | Oracle unavailable after execution | INCONCLUSIVE |
| V20 | Conflicting credible oracles | Oracle residual; no unsupported verdict |
| V21 | Out-of-domain diagnostic fails | No automatic falsification |
| V22 | Nonunique valid output | Property-based comparison |
| V23 | Case budget exhausted | Stop before next case |
| V24 | Unauthorized network request | Block and record security residual |
| V25 | Implementation repaired | New variant/attempt; preserve old evidence |
| V26 | Shared SI–LLM candidate | Independent validation still required |
| V27 | Same key, two implementations | Separate attempts |
| V28 | Synthetic fixture labeled empirical | Reject evidence classification |
| V29 | Passing finite suite promoted as theorem | Reject scope expansion |
| V30 | Historical evidence corrected | Append superseding record |
| V31 | LLM-only validated candidate | Relay hypothesis, not automatic tree edit |
| V32 | Held-out case exposed during learning | Flag contamination; exclude or rerun comparison |

## 20. Implementation gates and explicit leftovers

Gate 0: schema and semantic reference conformance. Gate 1: deterministic digital plugin with independent oracle and resource limits. Gate 2: end-to-end evidence archival and negative closure. Gate 3: hybrid comparison with fixed validation budgets. Gate 4: evidence-governed structural relay and held-out operator evaluation.

Explicit leftovers include standalone schemas for plans, observations, residuals and promotion records; formal statistical acceptance protocols; proof-specific contracts; physical safety certification; automatic causal attribution; distributed evidence storage; calibrated confidence and complex scoring. The envelope and lifecycle vocabulary are proposed engineering choices, not established standards. No runtime implementation or empirical experiment is claimed by this document.

## 21. Companion documents and closing principle

- [IBMT-008 — Method Learning Closure and Domain Boundaries](../papers/IBMT-008-Method-Learning-Closure-and-Domain-Boundaries.md)
- [IBMT-009 — Digital-First Method Learning Hypothesis](../papers/IBMT-009-Digital-First-Method-Learning-Hypothesis.md)
- [IBMT-007 — Growing Transfer Intelligence](../papers/IBMT-007-Growing-Transfer-Intelligence-CCC-and-MDT.md)
- [SPEC-006 — Transfer Residual and Structural Relay](SPEC-006-Transfer-Residual-and-Structural-Relay.md) (planned)
- [EX-002 — Binary Search Method Transfer Lab](../examples/EX-002-Binary-Search-Method-Transfer-Lab.md) (planned)

> Generate proposals freely within declared constraints, validate them independently, preserve the scope of every conclusion, and learn from the difference between what was proposed and what was observed.

The purpose of execution is not merely to confirm a proposal. It is to produce trustworthy evidence that makes the next generation of method learning better informed.
