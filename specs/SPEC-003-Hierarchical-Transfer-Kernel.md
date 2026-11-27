# SPEC-003 — Hierarchical Transfer Kernel

**Project:** Imitation-Based Method Transfer (IBMT), Research Project No. 100  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Initiated:** 2026-11-26  
**Status:** Proposed normative MVP specification; runtime implementation pending  
**License:** Apache-2.0

## 1. Purpose and normative boundary

This specification defines the deterministic, fixed-operation SI kernel described in [IBMT-005](../papers/IBMT-005-Hierarchical-Method-Transfer-MVP-Algorithm.md). It consumes the native method records of [SPEC-001](SPEC-001-Subject-SOS-Method-Schema.md) and the organizational snapshots of [SPEC-002](SPEC-002-Method-Cluster-and-Differential-Tree-Schema.md). It produces structurally admitted transfer proposals, not validated methods.

MUST, MUST NOT, SHOULD and MAY denote requirements, prohibitions, recommendations and optional behavior respectively. Conformance is relative to this version. The kernel MUST be executable without an LLM, external generative service, learned ranking model or autonomous organization-growth mechanism.

The principal research question is whether a small, explicit structural calculus can generate useful previously unstored method proposals from existing method knowledge. The specification defines how to test that question; it does not establish empirical utility.

![Hierarchical transfer MVP](../figures/Fig-005-Hierarchical-Method-Transfer-MVP.png)

## 2. Dependency and trust model

The native library owns method identity and semantic bindings. The organization owns method clusters, field mappings and scoped hierarchy assertions. The kernel owns admission decisions and search traces. A domain plugin owns execution and independent validation under SPEC-005. Structural relay under SPEC-006 owns proposed changes to the organization.

All input snapshots MUST be immutable for the duration of a run. The kernel MUST pin the registry, method, evidence and organization revisions and resolve them consistently. It MUST NOT silently substitute newer revisions, infer absent edges, modify source methods, or promote candidates to validated cluster members.

A conformant organization is a prerequisite, not evidence of behavioral correctness. Its declared assertions may subsequently be falsified. A kernel decision remains reproducible against its original snapshot even when later evidence supersedes that snapshot.

## 3. Canonical objects and source eligibility

A complete native method is `M=(S,A,O,B)` in the field order `subject`, `state_a`, `operation`, `state_b`. Every binding MUST have mode `constrained` and a resolved `(id, revision)` reference. The operation contract MUST resolve under SPEC-001.

The source MUST belong to the pinned cluster, be complete, match its domain and operation, and satisfy the selected source policy. The default `validated_only` policy requires a validated membership with applicable evidence. The optional `include_reference_only` policy admits reference-only members as exploratory sources, preserving their status and evidence limitations. Neither policy certifies target feasibility.

Partial records are legitimate method knowledge but are ineligible for complete pair admission. They MAY be returned by a separate retrieval or clarification path. Unknown, unspecified and unconstrained bindings MUST NOT be interpreted as universal matches.

A target is a complete proposed native record or a complete semantic tuple awaiting materialization as such a record. Generated records MUST use SPEC-001 provenance with origin `si`, source references and a trace reference. A generated ID MUST NOT overwrite a native record. Semantic identity and record identity remain distinct.

## 4. Task contract

A task MUST specify its domain, pinned organization, task-context reference, fixed operation, finite allowed binding domains for S/A/B, source policy and resource budgets. The context MUST resolve to immutable task constraints, scope applicability rules and the operation contract. A finite domain is a list of permissible semantic references, not a hierarchy declaration.

Joint constraints MAY restrict combinations, for example a comparator contract that depends on both subject and input state. For the MVP these MUST be deterministic, versioned predicates supplied by the task context. They return PASS, FAIL or UNRESOLVED with diagnostics. No arbitrary code supplied by a candidate is executed by the kernel. An absent joint constraint is the explicit constant PASS predicate, not an unknown constraint.

An open-ended question MUST first be converted into finite domains by a separate task-planning or retrieval stage. An empty allowed domain means no bindings are permitted; it does not mean all bindings are permitted. A missing domain is an invalid generation request. Pair evaluation may use singleton domains for the supplied target.

## 5. Machine-readable request envelope

The following JSON Schema Draft 2020-12 defines the generation request. Reference syntax is identical to SPEC-001/002. Cross-reference resolution, scope checks and budget enforcement are semantic obligations outside JSON Schema.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "IBMT Kernel Generation Request v0.1.0",
  "type": "object",
  "additionalProperties": false,
  "required": ["schema_version", "task_id", "domain", "organization", "context", "operation", "domains", "source_policy", "budgets"],
  "properties": {
    "schema_version": {"const": "0.1.0"},
    "task_id": {"$ref": "#/$defs/id"},
    "domain": {"$ref": "#/$defs/id"},
    "organization": {"$ref": "#/$defs/ref"},
    "context": {"$ref": "#/$defs/ref"},
    "operation": {"$ref": "#/$defs/ref"},
    "domains": {
      "type": "object", "additionalProperties": false,
      "required": ["subject", "state_a", "state_b"],
      "properties": {
        "subject": {"$ref": "#/$defs/domain"},
        "state_a": {"$ref": "#/$defs/domain"},
        "state_b": {"$ref": "#/$defs/domain"}
      }
    },
    "source_policy": {"enum": ["validated_only", "include_reference_only"]},
    "budgets": {
      "type": "object", "additionalProperties": false,
      "required": ["work", "unique_candidates", "diagnostics"],
      "properties": {
        "work": {"type": "integer", "minimum": 1},
        "unique_candidates": {"type": "integer", "minimum": 1},
        "diagnostics": {"type": "integer", "minimum": 0}
      }
    }
  },
  "$defs": {
    "id": {"type": "string", "minLength": 1, "pattern": "^[A-Za-z0-9][A-Za-z0-9._:/-]*$"},
    "ref": {
      "type": "object", "additionalProperties": false,
      "required": ["id", "revision"],
      "properties": {"id": {"$ref": "#/$defs/id"}, "revision": {"type": "integer", "minimum": 1}}
    },
    "domain": {"type": "array", "uniqueItems": true, "items": {"$ref": "#/$defs/ref"}}
  }
}
```

## 6. Fixed-operation grammar

For source M1 and target M2, require exact resolved operation reference equality:

```text
O1 == O2 == task.operation == cluster.operation
```

The operation contract revision and applicability MUST be resolved. Equal display names, similar code, sibling operation nodes or LLM judgments are insufficient. Known contract incompatibility is FAIL; unknown applicability is UNRESOLVED. A broken snapshot or unresolved mandatory task reference is a configuration error.

The operation tree remains part of the organizational snapshot but MUST NOT expand the operation neighborhood in this kernel. Operation replacement, composition and operation-level Delta learning belong to EXT-001.

## 7. Hierarchical relation calculus

For each role r in S/A/B, invoke the SPEC-002 relation interface on the pinned role tree and task context. The permitted relation is:

`R_r(x,y) = Same(x,y) OR Sibling(x,y) OR Descendant(x,y)`.

Same means equal resolved references with valid mappings and scope. Sibling means distinct nodes sharing one immediate non-null parent. Descendant means a nonempty directed path from source to target. Sibling requires both incoming assertions; descendant requires every path assertion. A target ancestor, cousin or unrelated node is not admitted. Missing mappings produce UNRESOLVED, including when the two reference strings happen to be equal.

The union is not a mathematical equivalence relation and MUST NOT be transitively closed. In particular, a sibling step followed by a descendant step does not authorize a direct source-to-target transfer unless the final pair independently satisfies the calculus.

## 8. Admission algebra

Define checks for operation, task scope and joint constraints, plus the three field relations. Combine them using the following three-valued conjunction:

| Inputs | Result |
|---|---|
| At least one FAIL | FAIL |
| No FAIL and at least one UNRESOLVED | UNRESOLVED |
| All PASS | PASS |

Configuration errors and incomplete execution due to budget exhaustion are outside this algebra. They MUST NOT be converted to FAIL or PASS.

A PASS yields `FORMAL_TRANSFER_PROPOSAL`. If all three field relations are SAME, classify it as `IMITATION`; otherwise classify it as `HIERARCHICAL_TRANSFER`. Both require independent validation. A FAIL yields `REJECTED`; UNRESOLVED yields `UNRESOLVED`. The classification concerns structural admission, not whether a target is a novel algorithm or an existing generic implementation.

## 9. Algorithm A — pair evaluation

```text
EVALUATE(source, target, task, pinned_snapshot, meter):
    require conformant configuration and eligible source
    require complete, semantically conformant source and target
    checks = []
    checks += operation_check(source, target, task)
    checks += target_domain_and_scope_check(target, task)
    checks += joint_constraint_check(target, task)
    for role in [subject, state_a, state_b]:
        checks += relation(tree[role], source[role].ref,
                           target[role].ref, task.context)
    decision = conjunction(checks)
    if decision == PASS:
        kind = IMITATION if all role witnesses are SAME
                         else HIERARCHICAL_TRANSFER
        return proposal(kind, checks, source, target, task)
    return diagnostic(decision, checks, source, target, task)
```

Every primitive is metered as defined in Section 12. If the budget expires before the decision is complete, the pair is unfinished and MUST NOT be emitted as a decided pair. Implementations SHOULD preserve all completed checks, even after a known FAIL, for localization. An optional short-circuit profile MUST declare which checks were not evaluated; it cannot claim complete diagnostic coverage.

## 10. Algorithm B — bounded candidate generation

For each eligible source and role, form the finite intersection of the task domain and the structural neighborhood consisting of self, immediate siblings and descendants. To preserve unresolved diagnostics, the reference implementation MAY simply enumerate the full finite Cartesian product and call Algorithm A. An optimized implementation MAY prune known structural failures but MUST NOT silently discard unknown mappings or scope applicability. It MUST declare whether diagnostics cover every pair or only visited pairs.

```text
GENERATE(task, snapshot):
    validate and pin configuration
    initialize meter, output, counters
    for source in stable eligible source order:
        charge source inspection
        for tuple in lazy stable product(task.domains[S],
                                        task.domains[A],
                                        task.domains[B]):
            charge tuple inspection
            target = bind(tuple, task.operation, task.domain)
            decision = EVALUATE(source, target, task, snapshot, meter)
            if decision is admitted:
                key = semantic_key(target, task.context)
                if key already emitted:
                    append source-specific provenance and witnesses
                else:
                    emit candidate with validation_required = true
                    if unique candidate limit reached:
                        return TRUNCATED(CANDIDATE_LIMIT)
            else:
                count outcome and retain diagnostic if capacity permits
    return COMPLETE
```

On work exhaustion return `TRUNCATED(WORK_LIMIT)` with committed results. A candidate-limit stop may conservatively report TRUNCATED even when the last candidate was the final pair. COMPLETE requires proof that the declared search space was exhausted. Optimized traversal must preserve admitted candidate sets for exhaustive runs; bounded runs may differ unless they preserve the reference traversal order and metering profile.

## 11. Ordering, identity and provenance

Sort references by ASCII identifier then numeric revision. Sort sources by method reference. Enumerate the Cartesian product lexicographically in S/A/B order. Input array order MUST NOT change reference-profile results. Duplicate task-domain references are rejected by schema.

The semantic key is a structured sequence containing domain, ordered S/A/O/B reference pairs and task-context reference. Operation contract identity is represented by the resolved operation revision and pinned registry; if separately versioned, its reference MUST also be included. Do not concatenate identifiers with ambiguous delimiters. A hash is optional and requires versioned canonicalization.

One semantic candidate may have several source paths. Each path MUST retain source reference, membership status, applicable evidence references, three witnesses, assumptions and diagnostics. A candidate can have both imitation and transfer paths; classification is per path, not a single overwritten candidate label. A truncated result MUST NOT claim that all possible provenance paths were collected.

Existing native tuples are marked `stored_tuple`; absent tuples are marked `unstored_tuple` relative to the pinned library. Neither label establishes algorithmic novelty. A generic implementation reused on a new data type may represent a new task binding without a new algorithm.

## 12. Resource accounting and completeness

The reference work profile `ref-v1` charges one unit before each source inspection, tuple inspection, semantic reference lookup, scope predicate invocation, joint predicate invocation, tree-node or edge inspection, witness item construction, and provenance insertion. A primitive must not begin if its charge exceeds the remaining budget. Composite predicates must have bounded internal work or expose additional metered primitives. Index construction and configuration validation are separately bounded and reported as setup cost; a run budget alone does not constrain setup.

An unfinished pair is not committed. Candidate insertion and its provenance are atomic; implementations reserve or charge the necessary output work before commit. The diagnostic budget limits retained diagnostic records, not evaluation or aggregate counts. Work and candidate limits bound search; neither is a confidence score. Implementations SHOULD additionally enforce memory and wall-clock limits, reporting the distinct interruption reason and not treating an interrupted run as exhaustive.

For n eligible sources and domain sizes dS,dA,dB, at most n*dS*dA*dB pairs exist. With parent-pointer trees of maximum depth h, relation traversal is O(h) per role, excluding scope predicate and evidence-resolution cost. The exhaustive reference traversal is O(n*dS*dA*dB*(h+q)) where q bounds other per-pair work; output and setup costs are additional. Indexes can reduce visited pairs but cannot eliminate worst-case output growth. No asymptotic advantage over unconstrained substitution is asserted without measurement.

## 13. Output contract

The following logical interface is normative; a standalone result JSON Schema is deferred until the execution and fusion contracts are integrated.

| Field | Requirement |
|---|---|
| schema_version, task_id | Required; identify request |
| snapshot_refs, context, operation | Required; pin all dependencies |
| kernel_version, work_profile | Required; reproducibility |
| status | COMPLETE, TRUNCATED, or CONFIGURATION_ERROR |
| stop_reason | null for COMPLETE; explicit code otherwise |
| candidates | Unique admitted semantic tuples with all collected paths |
| diagnostics | Bounded rejected/unresolved pair records |
| counters | Visited, decided, admitted paths, rejected, unresolved, unique candidates, omitted diagnostics, work consumed |
| coverage | Search space, diagnostic coverage profile, provenance completeness |

Every candidate MUST contain a complete target tuple, semantic key, source paths, `validation_required: true`, and stored/unstored classification. Every PASS path MUST contain the full SPEC-002 Relation Witness for each of S/A/B, plus operation and task checks. Witnesses are structural evidence only. Configuration errors MUST NOT return newly admitted candidates from an invalid configuration. Runtime infrastructure failures MUST be separately identified; a partial run may preserve committed results but cannot be marked COMPLETE.

## 14. Residual and error localization

| Code | Layer | Meaning |
|---|---|---|
| K_INVALID_REQUEST | Configuration | Request schema or task reference invalid |
| K_INVALID_SNAPSHOT | Configuration | Snapshot inconsistency or topology violation |
| K_SOURCE_INELIGIBLE | Eligibility | Partial, excluded or nonmember source |
| K_OPERATION_MISMATCH | Pair FAIL | Fixed operation differs |
| K_TASK_DOMAIN_MISMATCH | Pair FAIL | Target outside declared finite domain |
| K_SCOPE_CONFLICT | Pair FAIL | Known scope incompatibility |
| K_NO_RELATION | Pair FAIL | Known nonadmitted hierarchy relation |
| K_JOINT_CONFLICT | Pair FAIL | Known joint constraint violation |
| K_MAPPING_MISSING | Pair UNRESOLVED | Role mapping absent |
| K_SCOPE_UNKNOWN | Pair UNRESOLVED | Scope applicability not established |
| K_JOINT_UNKNOWN | Pair UNRESOLVED | Joint constraint undecidable with available evidence |
| K_WORK_LIMIT | Search | Work exhausted |
| K_CANDIDATE_LIMIT | Search | Unique candidate limit reached |

Codes wrap rather than replace upstream SPEC-001/002 diagnostics. Each residual preserves task, source/target references where available, role, snapshot, check status and evidence or missing evidence. A known rejection is not necessarily a defect in the hierarchy; an unresolved relation is not a negative training label. Later execution failure is a distinct compatibility residual under SPEC-005/006.

## 15. Worked digital fixture

Use the binary-search operation and the StateA tree in SPEC-002. Let a source bind integer-search subject, ordered integer input, binary search, and index-or-not-found output. For this illustrative fixture, assume the subject tree explicitly places timestamp-search and integer-search subjects under one immediate parent; the StateB tree maps the identical index-or-not-found reference. All scopes are applicable and the operation is unchanged.

| Target input | StateA relation from integer | Expected pair outcome, other checks PASS |
|---|---|---|
| integer | SAME | IMITATION if subject also SAME |
| timestamp | SIBLING | HIERARCHICAL_TRANSFER |
| UTC timestamp | Cousin (not sibling or descendant) | REJECTED |
| ordered root | Ancestor | REJECTED |
| unmapped float | Missing mapping | UNRESOLVED |

From timestamp input to UTC timestamp input the StateA relation is DESCENDANT. This does not license integer-to-UTC transfer through transitive closure. A subsequent validated timestamp method may serve as a new source in a later pinned snapshot.

The timestamp candidate still requires a consistent ordering comparator, valid index semantics, empty-input handling and duplicate policy. These are domain validation obligations, not consequences of the sibling witness. An implementation using an already generic binary search should record generic reuse rather than claim discovery of a new search algorithm.

## 16. Conformance test matrix

All tests below are required for the reference profile unless explicitly marked optional. Fixtures must include immutable references, scoped assertions and independently declared expected outcomes.

| ID | Fixture | Expected |
|---|---|---|
| K01 | All four references identical, mapped and scoped | PASS, imitation |
| K02 | Subject direct sibling only | PASS, transfer |
| K03 | StateA strict descendant only | PASS, transfer |
| K04 | StateB direct sibling only | PASS, transfer |
| K05 | Three different permitted relations | PASS, transfer |
| K06 | Target ancestor | FAIL |
| K07 | Target cousin | FAIL |
| K08 | Sibling then descendant shortcut | FAIL |
| K09 | Operation sibling | FAIL |
| K10 | Same operation label, different revision | FAIL |
| K11 | Missing role mapping | UNRESOLVED |
| K12 | Equal refs but missing mapping | UNRESOLVED |
| K13 | Known incompatible edge scope | FAIL |
| K14 | Unknown edge scope | UNRESOLVED |
| K15 | One FAIL and one UNRESOLVED | FAIL, preserve both |
| K16 | Partial source | Ineligible; no proposal |
| K17 | Partial target | No complete pair admission |
| K18 | Reference-only source under default policy | Excluded |
| K19 | Reference-only source under exploratory policy | Eligible with provenance limitation |
| K20 | Cyclic tree or mixed snapshot revisions | Configuration error |
| K21 | Target outside finite domain | FAIL |
| K22 | Joint constraint known false | FAIL |
| K23 | Joint constraint unknown | UNRESOLVED |
| K24 | Two sources yield identical target | One candidate, two paths if exhaustive |
| K25 | Empty domain | COMPLETE, zero candidates if setup succeeds |
| K26 | Candidate limit reached | TRUNCATED or independently proven exhaustive |
| K27 | Work expires during witness construction | No unfinished proposal committed |
| K28 | Diagnostic limit zero | Counts retained, diagnostics omitted |
| K29 | Reordered input arrays | Identical reference-profile results |
| K30 | Indexed versus exhaustive traversal | Same admitted set when exhaustive |
| K31 | Stored tuple and unstored tuple | Correct separate labels |
| K32 | Structural PASS but execution counterexample | Admission preserved; validation fails separately |

## 17. Hybrid and validation interfaces

SPEC-004 consumes admitted SI candidates and unresolved diagnostics without rewriting the SI decision. Independently generated LLM candidates may enter a separate hybrid queue if they satisfy the common schema, resolution, task and fixed-operation requirements, even if the SI relation predicate fails. Such candidates MUST NOT be relabeled SI-admitted. LLM evaluation of an SI proposal is distinct from independent generation.

SPEC-005 consumes candidates with explicit assumptions, task context and provenance. Only independent execution or appropriate formal verification can establish scoped validity. Falsified and inconclusive outcomes remain distinct. SPEC-006 receives residuals and evidence to propose versioned structural changes; it MUST NOT retroactively modify the snapshot used by a prior run.

## 18. Implementation and experimental gates

1. Implement schema validation and snapshot resolution against SPEC-001/002.
2. Implement deterministic relation witnesses and pair evaluation.
3. Implement exhaustive finite generation, metering, deduplication and diagnostics.
4. Run the conformance matrix before introducing indexes or LLM integration.
5. Execute EX-002 binary-search fixtures with independent test oracles.
6. Compare exact imitation, unconstrained substitution and hierarchical generation under declared resource budgets. Measure unique validated unstored tuples, false admissions, missed valid candidates, work, setup cost and validation cost separately.
7. Only after baseline closure, introduce SPEC-004 and later operator-growth experiments.

Conformance establishes agreement with the specification, not research effectiveness. A negative result is valuable: a hierarchy that does not improve useful proposal discovery under comparable budgets should be revised or rejected rather than defended through post-hoc scoring.

## 19. Explicit leftovers

Operation transfer; cross-cluster transfer; multiple inheritance; automatic perspective discovery; weighted scoring; unrestricted method composition; automatic CCC/MDT growth; learned search ordering; distributed Mountain-Echo retrieval; automatic registry resolution; and general cross-domain closure are outside this kernel. A resumable cursor protocol and a standalone output schema are also deferred. The kernel is deliberately small enough to serve as an independent baseline for these extensions.

## 20. Companion documents

- [IBMT-005 — Algorithm rationale](../papers/IBMT-005-Hierarchical-Method-Transfer-MVP-Algorithm.md)
- [SPEC-001 — Native method schema](SPEC-001-Subject-SOS-Method-Schema.md)
- [SPEC-002 — Organizational schema](SPEC-002-Method-Cluster-and-Differential-Tree-Schema.md)
- [SPEC-004 — Dual-plane candidate fusion](SPEC-004-SI-LLM-Dual-Plane-and-Candidate-Fusion.md)
- [SPEC-005 — Execution and validation](SPEC-005-Execution-Validation-and-Evidence-Contract.md)
- [SPEC-006 — Residual and relay](SPEC-006-Transfer-Residual-and-Structural-Relay.md)
- [EX-002 — Binary search lab](../examples/EX-002-Binary-Search-Method-Transfer-Lab.md)
- [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md)

## 21. Closing principle

Generate structurally justified proposals, preserve their limitations, and let independent evidence decide their validity. The first kernel is not intended to solve every transfer problem. It is intended to make one important class of transfer problems explicit, reproducible and open to collective learning.
