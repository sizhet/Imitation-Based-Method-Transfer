# SPEC-002 — Method Cluster and Differential Tree Schema

**Project:** IBMT — Imitation-Based Method Transfer  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** 0.1.0  
**Status:** Proposed MVP specification; runtime conformance pending  
**Research Project:** No. 100  
**License:** Apache-2.0

## 1. Purpose and scope

This specification defines the organizational snapshot consumed by the hierarchical transfer kernel. It operationalizes [IBMT-004](../papers/IBMT-004-Method-Clusters-and-Hierarchical-Differential-Trees.md) and complements [SPEC-001](SPEC-001-Subject-SOS-Method-Schema.md). Its objective is to make accumulated method knowledge addressable through bounded, contextual, reproducible hierarchical relations without modifying native method records.

The MVP uses curated clusters, one declared perspective context per cluster snapshot, four role-specific rooted trees, and a fixed operation contract. It does not require a distributed search service, automatic ontology induction, scoring, or an LLM. MUST, SHOULD and MAY have the meanings established in SPEC-001.

## 2. Separation of organizational responsibilities

| Object | Responsibility | Not implied |
|---|---|---|
| Native method | Subject-SOS assertion and provenance | Executability |
| Method cluster | Bounded collection under an anchor and context | Pairwise transferability |
| Transfer episode | Historical source-to-target attempt and evidence | Field ancestry |
| Differential tree | Contextual field refinement and localization | Behavioral equivalence |
| Relation witness | Reproducible structural decision | Practical validity |

A native method MAY appear in multiple clusters. A field node MAY index multiple methods. A method lineage sibling need not be a field sibling. An abstract common anchor is not a historical source merely because it describes several members.

![Four differential trees](../figures/Fig-004-Method-Clusters-and-Four-Differential-Trees.png)

## 3. Identity, scope and snapshots

All references use SPEC-001's `{id, revision}` representation. Entity kinds remain `subject`, `state_a`, `operation`, and `state_b`. Identifiers are case-sensitive and revisions positive integers. The organization MUST pin a registry snapshot, a method-library snapshot, an evidence snapshot, and a perspective definition. Each snapshot reference resolves to immutable content for the duration of a run.

The organization snapshot is the atomic unit of publication. Its four tree references MUST resolve to the exact embedded trees. A changed membership, edge, scope, or perspective requires a new organization revision; changed trees also require new tree revisions. Old witnesses remain attached to old revisions. No automatic upgrade to the latest revision is permitted.

The domain and scope references MUST resolve to policies defining permitted entities, tasks and applicability conditions. Scope is not a free-text similarity label. Unknown applicability is unresolved rather than implicitly permitted. Cross-cluster and cross-domain traversal are disabled in the default profile.

## 4. Method cluster

A cluster declares a common anchor, fixed operation, domain, perspective, scope, member list, and transfer episode references. The anchor kind is either `historical_method` or `abstract_template`. The former resolves to a native method; the latter resolves to a separately defined template. Both MUST be consistent with the fixed operation and scope. An abstract template need not be executable or complete.

Membership records distinguish `validated` and `reference_only`. Validated membership requires a resolved evidence record supporting the method in its stated scope. Reference-only members may support retrieval and question generation, but are not eligible source methods. A source also MUST satisfy SPEC-001 completeness, resolution, and task-relevant evidence requirements. Evidence for one context does not automatically qualify a source for another.

Failed and inconclusive episodes MAY be referenced by the cluster for residual analysis, but MUST NOT confer validated membership. Membership does not require every pair of members to be connected by a successful transfer episode. Historical lineage is reconstructed from episode records, not from tree edges or template membership.

## 5. Four differential trees

For cluster C and perspective context P, the organization contains exactly one tree for each role:

```text
T_S = subject
T_A = state_a
T_O = operation
T_B = state_b
```

Each tree MUST have exactly one root, one designated parent for each non-root node, no cycles, and full reachability from its root. Nodes bind to resolved versioned semantic entities of the corresponding role. Within a tree, each entity reference MUST map to exactly one node. This injective mapping is a simplifying MVP decision: aliases, multiple parents and multiple projections within one role are deferred. Separate snapshots MAY express different perspectives.

The operation tree MAY contain only the fixed operation as its root. Additional operation nodes may support organization but MUST NOT authorize operation substitution in the basic kernel.

A node ID is local to its tree revision. Semantic identity is the resolved entity reference, not the local node ID or display label. Structural grouping nodes MUST also resolve to role-specific registry concepts; arbitrary synthetic roots are not implicitly admissible target bindings.

## 6. Differential edges and semantic obligations

Each non-root node carries an incoming edge with a designated parent, a differential description, assertion references and a scope reference. The edge direction is parent to child. The assertions MUST declare contextual refinement under the pinned perspective, including retained constraints and distinguishing constraints. A mere similarity score, co-occurrence, or shared spelling is insufficient.

The root has no incoming edge. Edge scopes MUST be compatible with the cluster scope. A relation query must establish applicability of all required edge assertions to the task context. An explicitly out-of-scope assertion cannot support a positive witness; unknown applicability produces UNRESOLVED unless another mandatory condition already fails.

Topology conformance does not prove the truth of refinement assertions. Curators MUST record their basis and preserve counterexamples. A false semantic assertion may survive topology checks and must remain subject to independent validation and revision.

## 7. Machine-readable organization schema

The following Draft 2020-12 JSON Schema specifies the proposed organization envelope. Reference resolution, role consistency, uniqueness by key, graph properties, and evidence applicability are semantic checks beyond JSON Schema.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "IBMT Organization Snapshot v0.1.0",
  "type": "object",
  "additionalProperties": false,
  "required": ["schema_version", "id", "revision", "registry_snapshot", "method_snapshot", "evidence_snapshot", "cluster", "trees"],
  "properties": {
    "schema_version": {"const": "0.1.0"},
    "id": {"$ref": "#/$defs/id"},
    "revision": {"type": "integer", "minimum": 1},
    "registry_snapshot": {"$ref": "#/$defs/ref"},
    "method_snapshot": {"$ref": "#/$defs/ref"},
    "evidence_snapshot": {"$ref": "#/$defs/ref"},
    "cluster": {"$ref": "#/$defs/cluster"},
    "trees": {
      "type": "object", "additionalProperties": false,
      "required": ["subject", "state_a", "operation", "state_b"],
      "properties": {
        "subject": {"$ref": "#/$defs/tree"},
        "state_a": {"$ref": "#/$defs/tree"},
        "operation": {"$ref": "#/$defs/tree"},
        "state_b": {"$ref": "#/$defs/tree"}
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
    "refs": {"type": "array", "items": {"$ref": "#/$defs/ref"}, "uniqueItems": true},
    "cluster": {
      "type": "object", "additionalProperties": false,
      "required": ["id", "revision", "domain", "anchor", "operation", "perspective", "scope", "members", "episodes"],
      "properties": {
        "id": {"$ref": "#/$defs/id"}, "revision": {"type": "integer", "minimum": 1},
        "domain": {"$ref": "#/$defs/id"},
        "anchor": {
          "type": "object", "additionalProperties": false, "required": ["kind", "ref"],
          "properties": {"kind": {"enum": ["historical_method", "abstract_template"]}, "ref": {"$ref": "#/$defs/ref"}}
        },
        "operation": {"$ref": "#/$defs/ref"}, "perspective": {"$ref": "#/$defs/ref"}, "scope": {"$ref": "#/$defs/ref"},
        "members": {"type": "array", "items": {"$ref": "#/$defs/member"}},
        "episodes": {"$ref": "#/$defs/refs"}
      }
    },
    "member": {
      "type": "object", "additionalProperties": false,
      "required": ["method", "status", "evidence"],
      "properties": {"method": {"$ref": "#/$defs/ref"}, "status": {"enum": ["validated", "reference_only"]}, "evidence": {"$ref": "#/$defs/refs"}},
      "if": {"properties": {"status": {"const": "validated"}}},
      "then": {"properties": {"evidence": {"minItems": 1}}}
    },
    "tree": {
      "type": "object", "additionalProperties": false,
      "required": ["id", "revision", "role", "perspective", "root", "nodes"],
      "properties": {
        "id": {"$ref": "#/$defs/id"}, "revision": {"type": "integer", "minimum": 1},
        "role": {"enum": ["subject", "state_a", "operation", "state_b"]},
        "perspective": {"$ref": "#/$defs/ref"}, "root": {"$ref": "#/$defs/id"},
        "nodes": {"type": "array", "minItems": 1, "items": {"$ref": "#/$defs/node"}}
      }
    },
    "node": {
      "type": "object", "additionalProperties": false,
      "required": ["id", "entity", "incoming"],
      "properties": {
        "id": {"$ref": "#/$defs/id"}, "entity": {"$ref": "#/$defs/ref"},
        "incoming": {"oneOf": [{"type": "null"}, {"$ref": "#/$defs/edge"}]}
      }
    },
    "edge": {
      "type": "object", "additionalProperties": false,
      "required": ["parent", "delta", "assertions", "scope"],
      "properties": {
        "parent": {"$ref": "#/$defs/id"}, "delta": {"type": "string", "minLength": 1},
        "assertions": {"$ref": "#/$defs/refs", "minItems": 1}, "scope": {"$ref": "#/$defs/ref"}
      }
    }
  }
}
```

## 8. Semantic conformance procedure

```text
validate_organization(org):
    require schema_valid(org)
    pin_and_resolve_all_snapshots(org)
    resolve_cluster_anchor_operation_perspective_scope(org.cluster)
    require unique member method references
    for member in cluster.members:
        resolve native method; apply SPEC-001
        require method.domain == cluster.domain
        require method.operation.ref == cluster.operation
        resolve member.evidence
        if member.status == validated:
            require complete method and supporting evidence in declared scope
    resolve episode references and check lineage consistency
    require distinct tree identities across roles
    for role, tree in org.trees:
        require tree.role == role
        require tree.perspective == cluster.perspective
        require unique node IDs and unique entity references
        resolve every entity; require correct role and permitted domain
        require root exists and root.incoming == null
        require every other node has exactly one existing parent
        traverse from root; reject cycles and unreachable nodes
        resolve edge assertions and scope policies
        require assertions describe the declared refinement and perspective
    require fixed operation mapped in operation tree
    require all constrained slots of validated members mapped in role trees
    return CONFORMANT
```

Reference-only members with incomplete mappings MAY remain in the library, but cannot serve as basic transfer sources. A conformant organization with zero eligible sources is valid and yields an empty search, not a proof of impossibility.

## 9. Relation calculus

For source entity x and target entity y, resolve both to nodes in the same pinned role tree. Define:

- Same(x,y): equality of resolved `(id, revision)` references.
- Sibling(x,y): distinct nodes with the same immediate, non-null parent.
- Descendant(x,y): a nonempty downward path from x to y.

The relation is `Same OR Sibling OR Descendant`, subject to scope applicability. Same is tested first. Sibling requires both incoming assertions; Descendant requires every edge on the path. A root has no sibling. A target ancestor, cousin or merely distant common ancestor is not admitted. The union is neither generally symmetric nor transitive; it is not mathematical equivalence.

Operation equality remains mandatory even if its tree contains a sibling or descendant. The three other role relations are combined by AND in SPEC-003. Missing bindings and absent mappings MUST NOT be interpreted as wildcard matches.

## 10. Relation interface and witnesses

```text
relation(tree, source_ref, target_ref, task_context):
    require conformant pinned organization
    if required reference or mapping missing: return UNRESOLVED
    if source or target explicitly outside scope: return FAIL
    if scope applicability unknown: return UNRESOLVED
    if source_ref == target_ref: return PASS(SAME, [source_node])
    if distinct nodes share non-null immediate parent:
        return scoped_witness(SIBLING, [source_node, parent, target_node])
    path = downward_path(source_node, target_node)
    if path exists: return scoped_witness(DESCENDANT, path)
    return FAIL(NO_ADMITTED_RELATION)
```

`scoped_witness` returns FAIL for a known incompatible scope and UNRESOLVED for missing applicability evidence; otherwise PASS. The sibling path is an up/down witness, not a directed refinement path. A configuration error is distinct from all three relation outcomes.

A PASS witness MUST include organization, cluster, tree and perspective references, role, source and target entity references, local node IDs, relation kind, ordered path, edge assertion references and task-context reference. SAME has no edge assertions. FAIL and UNRESOLVED MUST preserve the reason, queried references and snapshot context. A witness certifies the declared structural relation only.

## 11. Worked digital fixture

The following is a synthetic fixture, not a report of a validated experiment. Registry definitions, policies and evidence records are assumed to be supplied by the test harness. A generic binary search contract is fixed. The subject is a search executor; StateB is a matching index or not-found result. StateA varies by ordered element domain.

```text
ordered-comparator-input (root)
├── ordered-integers
├── ordered-timestamps
│   └── ordered-utc-timestamps
└── ordered-strings
```

A minimal StateA tree instance follows. The other three trees can each consist of one root for the fixed entity. All edges declare refinement of the comparator-compatible ordered input contract.

```json
{
  "id": "tree.search.input", "revision": 1,
  "role": "state_a", "perspective": {"id": "perspective.search", "revision": 1},
  "root": "ordered",
  "nodes": [
    {"id": "ordered", "entity": {"id": "search.a.ordered", "revision": 1}, "incoming": null},
    {"id": "integer", "entity": {"id": "search.a.integer", "revision": 1}, "incoming": {"parent": "ordered", "delta": "Integer element domain; retain comparator-compatible ordering", "assertions": [{"id": "assert.integer", "revision": 1}], "scope": {"id": "scope.search", "revision": 1}}},
    {"id": "timestamp", "entity": {"id": "search.a.timestamp", "revision": 1}, "incoming": {"parent": "ordered", "delta": "Timestamp element domain; retain comparator-compatible ordering", "assertions": [{"id": "assert.timestamp", "revision": 1}], "scope": {"id": "scope.search", "revision": 1}}},
    {"id": "utc", "entity": {"id": "search.a.utc", "revision": 1}, "incoming": {"parent": "timestamp", "delta": "UTC-normalized timestamps", "assertions": [{"id": "assert.utc", "revision": 1}], "scope": {"id": "scope.search", "revision": 1}}},
    {"id": "string", "entity": {"id": "search.a.string", "revision": 1}, "incoming": {"parent": "ordered", "delta": "String element domain under declared comparator", "assertions": [{"id": "assert.string", "revision": 1}], "scope": {"id": "scope.search", "revision": 1}}}
  ]
}
```

| Source | Target | Expected structural result |
|---|---|---|
| integer | integer | PASS SAME |
| integer | timestamp | PASS SIBLING |
| timestamp | utc | PASS DESCENDANT |
| ordered | utc | PASS DESCENDANT |
| utc | timestamp | FAIL |
| integer | utc | FAIL |
| integer | absent mapping | UNRESOLVED |

All positive expectations assume applicable scope. An unsorted timestamp input must not be silently represented as an ordered timestamp input. If actual ordering is unknown, execution eligibility remains unresolved. If a tree omits a relevant constraint, the resulting false positive belongs in the residual ledger rather than being hidden by a new label.

## 12. Indexes and bounded retrieval

Build an entity-reference-to-node map, parent map and child adjacency lists. Reverse indexes from nodes to member references are derived from native records and MUST be rebuildable. They are not authoritative semantic storage.

For n nodes and n-1 edges, topology checking and index construction take O(n) time and space assuming constant-time map operations and excluding external resolution costs. Same and sibling queries take expected O(1) map operations; descendant checks take O(h) parent steps for height h. Optional DFS intervals enable constant-time ancestry checks after linear preprocessing, but emitting a path witness still costs O(path length). Scope and assertion resolution costs are additional.

Enumerating a source neighborhood includes itself, immediate siblings and descendants, filtered by task domain and scope. Enumeration MUST be bounded by explicit work and output budgets supplied by SPEC-003. Exhaustion must be reported separately from complete search. Stable ordering SHOULD use canonical reference pairs with lexicographic ID and numeric revision order.

## 13. Updates and structural relay

Organization changes are proposed as versioned deltas: add node, revise edge, reparent node, add or remove member, or revise scope. Each delta MUST identify its base snapshot, motivation, supporting evidence, affected objects and proposed result. Reparenting MUST trigger full topology checks and affected relation regression tests. Removal must not erase historical evidence or invalidate the reproducibility of earlier runs.

Publication is atomic: a failed conformance check leaves the previous snapshot active. A structurally conformant update still requires semantic review before promotion. New evidence can narrow or challenge a prior relation; it does not retroactively change a historical witness. Revalidation and supersession are recorded explicitly.

Repeated residuals may motivate new persistent perspectives, CCC coordination constraints or MDT organizations. Such structures are candidate operators until independently evaluated on held-out tasks. Automatic promotion and multi-plane relation composition are outside this profile.

## 14. Error and residual contract

| Code | Meaning | Class |
|---|---|---|
| ORG_SCHEMA_INVALID | Invalid envelope | Configuration |
| SNAPSHOT_UNAVAILABLE | Pinned content unavailable | Configuration |
| DUPLICATE_NODE | Repeated local node ID | Configuration |
| DUPLICATE_ENTITY | Ambiguous mapping within role | Configuration |
| TREE_ROOT_INVALID | Missing root or invalid incoming edge | Configuration |
| TREE_PARENT_INVALID | Missing or forbidden parent | Configuration |
| TREE_CYCLE_OR_DISCONNECTED | Invalid topology | Configuration |
| ROLE_MISMATCH | Entity or tree role mismatch | Configuration |
| PERSPECTIVE_MISMATCH | Inconsistent perspective | Configuration |
| ASSERTION_UNRESOLVED | Required structural assertion unavailable | Configuration |
| MEMBER_EVIDENCE_INVALID | Unsupported validated membership | Configuration |
| OPERATION_MISMATCH | Different operation contract | Configuration or query rejection, according to location |
| MAPPING_MISSING | Required query mapping absent | Unresolved |
| SCOPE_UNKNOWN | Applicability not established | Unresolved |
| SCOPE_EXCLUDED | Known scope violation | Fail |
| NO_ADMITTED_RELATION | Known pair outside neighborhood | Fail |
| BUDGET_EXHAUSTED | Search incomplete | Search status |

Errors MUST identify the affected snapshot and object or query. A structural failure is not a falsification of the proposed method. A domain execution failure after admission is a separate evidence event, governed by SPEC-005.

## 15. Conformance test matrix

| ID | Test | Expected |
|---|---|---|
| C01 | Four valid role trees | Accept shape |
| C02 | Missing operation tree | Reject shape |
| C03 | Extra role tree | Reject shape |
| C04 | Validated member with empty evidence | Reject shape |
| C05 | Duplicate member reference | Reject semantic check |
| C06 | Duplicate local node ID | Reject semantic check |
| C07 | Duplicate entity mapping | Reject semantic check |
| C08 | Root with incoming edge | Reject semantic check |
| C09 | Non-root without incoming edge | Reject semantic check |
| C10 | Missing parent | Reject semantic check |
| C11 | Disconnected cycle | Reject semantic check |
| C12 | Wrong registry entity kind | Reject semantic check |
| C13 | Wrong tree role or perspective | Reject semantic check |
| C14 | Unresolved edge assertion | Reject semantic check |
| C15 | Validated source lacks required mapping | Reject semantic check |
| C16 | Same reference pair | PASS SAME |
| C17 | Immediate distinct siblings | PASS SIBLING |
| C18 | Strict descendant | PASS DESCENDANT |
| C19 | Reverse descendant | FAIL |
| C20 | Cousins or distant common ancestor | FAIL |
| C21 | Missing query mapping | UNRESOLVED |
| C22 | Unknown edge scope | UNRESOLVED |
| C23 | Explicitly excluded edge scope | FAIL |
| C24 | Operation sibling substituted | Reject transfer |
| C25 | Reference-only member selected as source | Exclude |
| C26 | New snapshot changes parent | Old witness remains reproducible |
| C27 | Search budget exhausted | Incomplete search status |
| C28 | Structurally admitted but incompatible tuple | Independent validation may falsify |

These are proposed conformance requirements. Passing them is necessary for the relevant MVP components, not evidence of transfer effectiveness.

## 16. Explicit leftovers

The MVP deliberately leaves open automatic cluster formation, multiple inheritance, contextual alias equivalence, cross-cluster search, cross-version relation composition, operation transfer, scoring, learned edge semantics, distributed Mountain-Echo Search, and automatic CCC/MDT growth. These are research interfaces, not missing mandatory runtime features.

The principal empirical question is whether method-relevant trees improve validated discovery relative to generic taxonomies, exact imitation and bounded unconstrained substitution under comparable budgets. The organization schema alone cannot answer it.

## 17. Companion documents

- [SPEC-001 — Subject-SOS Method Schema](SPEC-001-Subject-SOS-Method-Schema.md)
- [SPEC-003 — Hierarchical Transfer Kernel](SPEC-003-Hierarchical-Transfer-Kernel.md)
- [SPEC-004 — SI–LLM Dual Plane and Candidate Fusion](SPEC-004-SI-LLM-Dual-Plane-and-Candidate-Fusion.md)
- [SPEC-005 — Execution, Validation and Evidence Contract](SPEC-005-Execution-Validation-and-Evidence-Contract.md)
- [SPEC-006 — Transfer Residual and Structural Relay](SPEC-006-Transfer-Residual-and-Structural-Relay.md)
- [IBMT-005 — Hierarchical Method Transfer MVP Algorithm](../papers/IBMT-005-Hierarchical-Method-Transfer-MVP-Algorithm.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

## 18. Implementation note

The embedded schema is intended for extraction into a standalone implementation asset. Registry, scope, evidence and template stores are external contracts; their full machine-readable schemas are not defined here. The illustrative tree is not a complete organization snapshot. Repository-relative links refer to planned companion assets. No DOI assignment, implementation completion or empirical validation is asserted by this specification.
