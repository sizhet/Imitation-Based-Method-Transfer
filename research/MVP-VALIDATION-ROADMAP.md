# IBMT — MVP Validation Roadmap

**Imitation-Based Method Transfer**  
**Research Project No. 100 | v0.1.0 | Engineering research roadmap**  
**Authors:** Sizhe Tan & GPT-Obot  
**Research initiation:** 2026-11-26  
**Status:** Proposed implementation and qualification plan; integrated runtime not yet demonstrated.

## 1. Objective: minimum structure, complete closure

The first engineering objective is not to implement the entire IBMT architecture. It is to establish a small, reproducible method-learning episode in which a task leads to a structurally justified transfer proposal, an executable implementation, independent validation, localized residuals and a versioned relay into the next episode.

The strategic hypothesis is digital-first, not digital-only. A controlled digital environment allows the investigation of method-learning mechanisms without making comprehensive physical-world understanding a prerequisite. This roadmap does not establish that digital-first development is universally superior, nor does it claim autonomous method learning has already been achieved.

The normative contracts remain [SPEC-001](../specs/SPEC-001-Subject-SOS-Method-Schema.md) through [SPEC-006](../specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md). Where this roadmap proposes an implementation convention, the specifications take precedence. A conflict must be recorded and resolved explicitly, not silently repaired in runtime code.

## 2. Current starting point and evidence boundary

The repository contains architecture papers, six specifications, six example laboratories and five extensions. The evidence register reports bounded executable fixtures. These are valuable reference cases, not an integrated implementation. In particular, manually supplied hierarchy facts, authored candidate queues and synthetic outcomes cannot establish automatic discovery or live SI–LLM complementarity.

| Existing asset | Use in implementation | Not yet established |
|---|---|---|
| SPEC-001/002 | Method and organization snapshots | Integrated registry and tree runtime |
| SPEC-003 | Fixed-operation reference kernel | Full conformance and bounded optimized search |
| SPEC-004 | Independent generation and fusion | Live LLM comparison |
| SPEC-005 | Execution and evidence contract | Integrated independent validation service |
| SPEC-006 | Residual and relay contract | Qualified learned operators |
| EX-002/003/004 | Digital regression fixtures | Generalization to unseen task families |
| EX-001/005 | Symbolic bio-inspired examples | Physical or biological validity |
| EX-006 and extensions | Comparative and advanced design seeds | Empirical superiority or autonomous growth |

Use [CLAIMS-AND-EVIDENCE](CLAIMS-AND-EVIDENCE.md) for evidence levels. Do not promote a claim merely because a milestone is scheduled or a fixture passes.

## 3. MVP scope and explicit leftovers

Include complete resolved Subject-SOS methods, pinned registries, one manually constructed method cluster, four role-specific differential trees, fixed Operation, finite target domains, deterministic three-state joint constraints, bounded reference enumeration, independent execution validation, and a human-reviewed versioned relay. Partial descriptions may be retained for later resolution but cannot enter the complete-tuple kernel as wildcards.

Exclude automatic hierarchy construction, Operation transformation, unrestricted composition, distributed Mountain-Echo Search, learned scoring, autonomous CCC/MDT construction, live LLM dependence, physical execution and self-modifying runtime code from the first closure. These are explicit leftovers, not missing mandatory features. The Operation tree is retained as an organizational asset but is not traversed to change Operation in this MVP.

The first closure ends at Phase 2. Phases 3–5 are research expansions, each independently gated.

## 4. Phase map and exit gates

| Phase | Deliverable | Hypotheses | Exit gate |
|---|---|---|---|
| 0 | Schema, registry, reference contracts | H-001 | G0: conformance |
| 1 | Pure SI bounded transfer | H-002, H-003 | G1: correct candidate enumeration |
| 2 | Executable digital closure | H-008 | G2: reproducible end-to-end episode and relay |
| 3 | Live heterogeneous comparison | H-004, H-005 | G3: controlled comparison completed |
| 4 | Perspective and operator qualification | H-006, H-007, H-009 | G4: held-out qualification and growth evaluation |
| 5 | Domain-plugin extension | H-010 | G5: second-domain conformance and evaluation |

A gate records PASS, FAIL or INCONCLUSIVE with evidence and unresolved obligations. Completing a comparative experiment does not require a favorable result; promotion of a claimed advantage does. A failed gate prevents dependent capability promotion, but does not prevent documentation or independent research.

## 5. Phase 0 — Conformance before runtime

Implement schema validation and semantic registry resolution separately. Validate immutable revisions, role and domain consistency, complete and partial bindings, canonical keys, tree parent uniqueness, cycle rejection, scope applicability and pinned snapshot references. Implement SAME, SIBLING and DESCENDANT with ordered witnesses; descendant is directional, sibling is not transitive, and missing mappings remain unresolved. Verify that all-SAME is imitation only when every admission condition passes.

Start with a local deterministic reference implementation. Python and JSON are proposed conveniences, not mandatory technologies. Extract the existing specification test cases into executable tests; do not count a written checklist as a passing test suite. Include malformed inputs, wrong revisions, unknown scopes, reversed descendants, conflicting joint constraints and missing mappings. Validate error handling before optimizing search.

**G0:** all mandatory applicable SPEC-001/002/003 conformance cases pass; test identifiers map to contract clauses; failures and deferred cases are recorded. No unresolved mandatory contract ambiguity is hidden behind a default. Produce a frozen fixture manifest and reproducible test command.

## 6. Phase 1 — Pure SI transfer kernel

Use EX-002 as the first integration target. The fixed operation is `FindFirstEqual@1`, returning the first matching index or -1 on a finite ascending random-access sequence under a deterministic total preorder. The source is an integer profile; candidate profiles include finite floats, strings and UTC epoch timestamps. The joint gate checks subject capability, input ordering, comparator and output obligations. A tree relation alone cannot establish these conditions.

Reconstruct the authored 100-combination fixture with actual tree traversal and registry resolution rather than hardcoded admission counts. The expected fixture outcome is 100 structural passes and four joint-admitted tuples, one imitation and three transfers, under the original fixture assumptions. Preserve the distinction between a newly admitted tuple and a genuinely new method: a generic lower-bound routine may already support every profile.

Implement the SPEC-003 exhaustive reference enumerator first. Stable ordering, work metering, diagnostic budgets, candidate caps and atomic candidate commitment are part of correctness. COMPLETE means the specified finite search was exhausted, not that all possible methods were discovered. TRUNCATED preserves coverage and stop reason; configuration errors are separate. Preserve multiple source paths while deduplicating semantic keys.

**G1:** reproduce the reference fixture and negative cases; verify deterministic replay and budget boundaries; compare any optimized enumerator against the exhaustive admitted set on finite tasks where both finish. Report H-002/H-003 only after the corresponding comparative experiments, not on the basis of G1 alone.

## 7. Phase 2 — First digital method-learning closure

Connect the kernel to a digital plugin and independent oracle under SPEC-005. Freeze the validation plan before testing. Execute candidates in a bounded environment without uncontrolled network, filesystem or external effects. Record implementation identity, inputs, oracle identity, expected and observed outcomes, resource use and scope. A successful run is evidence for the tested implementation and claim, not a proof of arbitrary applicability.

Use linear first-match search as the independent EX-002 oracle. Include empty sequences, duplicates, absent targets, invalid ordering, NaN and incompatible types. Inject the arbitrary-match mutant: a duplicate-containing sequence must expose the difference between any match and first match. Keep invalid inputs, implementation failures, oracle failures and resource exhaustion distinct.

Perform two linked episodes:

1. Freeze snapshot R1, generate and validate candidates, record a counterexample and localize the violated first-match obligation. Retain the failed implementation and evidence.
2. Propose a scoped repair or implementation variant; independently review the change; rerun regression and new qualification cases; commit an approved R2 snapshot with provenance and rollback reference. Run the next task against R2 and demonstrate that the retained knowledge is retrievable.

A manually proposed repair is sufficient for this engineering closure but is not autonomous operator learning. If no meaningful new validated method is found, record the closure as an engineering demonstration without claiming discovery success. The generic-reuse baseline remains mandatory for interpretation.

**G2:** a clean run produces all episode artifacts, reproduces expected positive and negative results, retains an auditable residual, commits an approved versioned update, and retrieves it in the next episode. The prior snapshot remains replayable. A second researcher should be able to reproduce the episode from the package; independent replication is a later evidence milestone. Evaluate H-008 against its declared closure criteria and report manual intervention explicitly.

## 8. Minimal runtime architecture

```text
Task + pinned snapshots
        |
Registry / schema / tree resolution
        |
Fixed-operation reference kernel
        |
Joint gate + candidate / diagnostic ledger
        |
Domain plugin + bounded execution
        |
Independent oracle + evidence envelope
        |
Residual localization + reviewed change
        |
Versioned snapshot -> next episode
```

Keep components as local modules initially, not mandatory microservices. The native method registry owns canonical identities; organization structures reference them. The plugin owns domain-specific execution and observation obligations. The oracle must not merely call the candidate implementation or reuse its unverified logic. The relay module must not silently alter frozen evidence or rewrite previous verdicts.

Proposed implementation layout (not existing files):

```text
implementation/
  README.md
  src/ibmt/{registry,organization,kernel,validation,relay}.py
  src/ibmt/plugins/binary_search.py
  fixtures/binary_search/
  tests/{conformance,integration,regression}/
  experiments/{manifests,runs}/
```

A command-line runner is sufficient. A database, web interface, distributed queue and model service are not prerequisites. Keep data formats versioned and exportable.

## 9. Episode artifact and reproducibility contract

Each run should retain a manifest with task, snapshot revisions, kernel and work profile, plugin and oracle versions, budgets, environment, seed where relevant, and exact replay command. Store request, candidate and diagnostic output, execution traces, evidence verdicts, residual records, change proposal, approval and snapshot diff. Use content hashes for immutable artifacts and avoid secrets or personal data in public traces.

Record all four validation verdicts (VALIDATED, FALSIFIED, INCONCLUSIVE, NOT_TESTED) and separate admission PASS/FAIL/UNRESOLVED from validation. No candidate disappears because it is inconvenient. If a run is interrupted, preserve its completed work and mark the unfinished part explicitly.

Example manifest skeleton (illustrative, not a normative schema):

```yaml
run_id: pilot-binary-search-001
phase: 2
status: PLANNED
hypotheses: [H-001, H-008]
operation: FindFirstEqual@1
snapshots: null  # resolve and freeze before execution
validation_plan: null
budget_profile: null
oracle_version: null
expected_artifacts:
  - candidate_ledger
  - evidence_ledger
  - residual_ledger
  - reviewed_snapshot_diff
  - replay_manifest
```

Null placeholders prevent execution until required fields are resolved. The actual runtime request and evidence records must follow the SPEC contracts.

## 10. Phase 3 — Heterogeneous method intelligence

After G2, introduce a real LLM as an independent proposal generator, separately from the contextual evaluator. Freeze the common task, fixed Operation and information access. Log model identifier, prompts, exposure, sampling settings, token use, latency, retries and failures. Independent generation means no exposure to the other generator's candidates before submission; it does not imply statistically independent errors.

Run SPEC-004 groups A–F: exact imitation, Pure SI, independent LLM, SI plus evaluator, independent fusion, bounded unconstrained substitution. Add generic reuse G where applicable. Keep semantic keys separate from implementation variants. LLM-only proposals must resolve to the common task contract but need not satisfy the SI-specific hierarchy gate; retain their provenance and admission route.

Compare equal validation budgets and equal end-to-end budgets separately. Use the same oracle and task split. The authored EX-006 replay is a regression case, not evidence of live complementarity. Report unique validated SI-only and LLM-only findings, shared errors, coverage, costs and uncertainty.

**G3:** a reproducible paired comparison with exposure control and complete cost accounting. A null or adverse fusion result is acceptable evidence; no advantage is promoted without satisfying H-004/H-005 criteria.

## 11. Phase 4 — Growing method intelligence

Collect validated episodes and recurring residuals. Propose one small operator before attempting general CCC/MDT generation. For example, an ordering/comparator adaptation or identity-projection lift may be considered, but first compare against ordinary parameterization and existing abstraction mechanisms. A candidate operator must specify inputs, preconditions, transformation, output, resource limits, evidence and scope.

Use development tasks for discovery, qualification tasks for operator approval, and untouched held-out task families for evaluation. Freeze all snapshots before evaluation. Keep group A original library, group B expanded library, and group C the same expanded library plus qualified operators. Compare B–A for knowledge accumulation and C–B for operator contribution. Count semantic discoveries separately from variants. Include construction, qualification and maintenance costs, both amortized and unamortized.

Investigate persistent versus on-demand perspectives only where recurring residuals justify the expense. Use a simple union or alternative organization baseline before adding multi-plane mechanisms. A learned operator that fails qualification remains a candidate; it cannot enter the active library by repetition or high score.

**G4:** complete independent qualification, regression and held-out comparison. Promote an operator only within its supported scope. Claim growth only if the predefined H-009 criteria are met; a single positive episode cannot establish sustained growth.

## 12. Phase 5 — Domain-plugin extension

Use EX-003 stable deduplication and EX-004 finite Horn reasoning as subsequent digital domains. These provide distinct execution and oracle obligations while remaining controllable. Freeze the common kernel and record every necessary core change, plugin change and adaptation cost. Compare against direct domain-specific methods and generic reuse. A plugin that hides the entire solution does not demonstrate transferable kernel intelligence.

EX-005 is a later symbolic robotics bridge. Physical simulation, hardware-in-the-loop and authorized physical trials require separate evidence and safety review. No symbolic readiness verdict authorizes physical execution.

**G5:** at least one additional digital domain completes the same closure protocol with documented kernel reuse and adaptation cost. Evaluate H-010 without extrapolating to universal applicability or embodied success.

## 13. Metrics, budgets and experimental discipline

Use the definitions in [TESTABLE-HYPOTHESES](TESTABLE-HYPOTHESES.md) and the baselines in [BASELINES-AND-RELATED-WORK](BASELINES-AND-RELATED-WORK.md). Record semantic yield, variant yield, task success, admission precision among tested candidates, finite reference coverage, closure rate, time to first valid, organization burden and growth benefit. Report denominators and untested candidates. Do not label incomplete search coverage as recall over an unknown universe.

Begin with deterministic fixture tests, then a small paired pilot (the earlier suggested 30 tasks is a planning target, not a powered sample size). Freeze effect thresholds and statistical analysis before confirmatory evaluation. Separate tuning from qualification and held-out evaluation. Record wall time, CPU, memory, validation calls, human labor and model costs where applicable; do not combine unlike units without an explicit conversion policy.

## 14. Practical work packages and stop rules

| Package | Proposed effort allocation | Output |
|---|---|---|
| WP0 | First | Contract review, fixture manifest, test harness |
| WP1 | Next | Registry, trees, exhaustive kernel |
| WP2 | Next | Binary-search plugin, oracle, evidence ledger |
| WP3 | Next | Residual localization, reviewed relay, replay |
| WP4 | Only after G2 | Digital pilot and live comparison preparation |
| WP5 | Only after evidence | Operator and domain expansion |

These are dependency priorities, not calendar commitments. For a small human–AI research team, avoid parallel expansion before the first closure. Stop a run when its budget is exhausted, an invariant fails, evidence becomes unreliable or safety boundaries are violated. Stop a research expansion when its prerequisite gate is unresolved. Preserve the residual and resume from a pinned snapshot rather than adding unreviewed complexity.

## 15. MVP acceptance checklist

- [ ] Required schema and semantic resolution tests pass.
- [ ] Tree relation witnesses and scope checks are reproducible.
- [ ] Exact imitation and nontrivial transfer are distinguished per source path.
- [ ] Fixed Operation and joint gate cannot be bypassed.
- [ ] Enumeration, deduplication, diagnostics and budget accounting conform.
- [ ] Independent oracle detects the known duplicate-match mutant.
- [ ] Invalid input and inconclusive execution are not treated as valid.
- [ ] Evidence scope, provenance and all verdicts are retained.
- [ ] Residual localization identifies an obligation without unsupported causal claims.
- [ ] Reviewed update produces a new immutable snapshot with rollback reference.
- [ ] Next episode retrieves the retained knowledge; previous episode replays.
- [ ] Generic reuse comparison and manual interventions are disclosed.
- [ ] Clean-environment replay instructions and artifact manifest are available.
- [ ] Claims registry records only evidence-supported changes.

All boxes are initially unchecked: this is an integration acceptance plan, not a report of completed tests. Existing fixture evidence remains valid only within its recorded scope.

## 16. Relay and closing principle

The eight P0 questions in [OPEN-QUESTIONS](OPEN-QUESTIONS.md)—OQ-001, 003, 005, 007, 008, 016, 023 and 027—define the minimum research obligations for the first closure. Record unresolved items in [OPEN-RESIDUALS-AND-RELAY](OPEN-RESIDUALS-AND-RELAY.md), including the failing gate, evidence, next bounded probe and owner or requested contribution. Update [STRUCTURAL-CLAIMS-REGISTRY](STRUCTURAL-CLAIMS-REGISTRY.md) only through traceable review.

The next implementation contribution should be a small conformance harness and a reproducible binary-search episode, not another expansion of the architecture. The research program can then grow through independently qualified increments.

> Build the smallest complete method-learning loop first. Preserve its failures, qualify its improvements, and expand only where evidence justifies the next structural step.
