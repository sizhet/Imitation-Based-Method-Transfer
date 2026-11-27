# IBMT — Testable Hypotheses

**Imitation-Based Method Transfer**  
**Research Project No. 100 | v0.1.0 | Research protocol proposal**  
**Authors:** Sizhe Tan & GPT-Obot  
**Research initiation:** 2026-11-26  
**Status:** Proposed experiments; not preregistered or executed comparative trials.

## 1. Research objective and scope

IBMT asks whether controlled relaxation of equivalence constraints can turn imitation into useful method transfer, and whether validated transfer experiences can subsequently improve the ability to learn methods. The digital-first thesis prioritizes environments in which methods can be expressed, executed, independently checked and relayed without first solving general physical-world understanding.

This document operationalizes H-001–H-010 from [CLAIMS-AND-EVIDENCE](CLAIMS-AND-EVIDENCE.md). It does not amend the six core specifications. H-001 is a conditional structural proposition; H-002–H-010 are empirical hypotheses. Existing E2 fixtures motivate experiments but do not establish comparative advantage. Integrated conformance (E3), controlled comparative evidence (E4), and independent replication (E5) remain future milestones.

## 2. Common experimental contract

Freeze a versioned task manifest before evaluation. Each task identifies a domain, target contract, source-library snapshot, organization snapshot, permitted operations, available tools, validation plan, oracle and resource ceiling. For fixed-operation trials, all generators receive the same operation contract. Operation-changing experiments are separate extension trials, not silent relaxations of the kernel.

The primary experimental unit is a task or a predeclared task family, not an individual oracle input, echo, candidate path or model token. Multiple stochastic runs are nested within tasks. Group related tasks to prevent near-duplicate leakage. Use development tasks for implementation and threshold tuning, qualification tasks for operator promotion, and untouched held-out families for final evaluation. Do not use held-out counterexamples to repair a system and then report its repaired performance on the same set as unseen performance.

Separate generator, evaluator and oracle roles. An LLM evaluator exposed to SI output is not an independent proposal generator. Record prompts, model versions, seeds where supported, exposure, retries, tools and stopping conditions. Independent validation means an oracle that does not merely reproduce the candidate's implementation logic; independent authorship and replication are stronger additional safeguards.

## 3. Outcome measures and accounting

| Measure | Operational definition |
|---|---|
| Semantic yield Y | Distinct validated target semantic keys per task, absent from the frozen source snapshot when novelty relative to the library is required. |
| Variant yield | Distinct validated implementation variants; never added to semantic yield. |
| Task success | At least one validated implementation satisfying the frozen target contract. |
| Admission precision | Validated among tested admitted candidates; report untested and inconclusive separately. |
| Reference coverage | Validated keys recovered divided by a known finite reference set, only where that set is available. |
| Closure rate | Fraction of tasks completing the required generation, execution, validation and evidence/relay stages. |
| Time to first valid | Elapsed time to first validated result; budget-stopped tasks are censored, not zero-time successes. |
| Organization burden | Build, update, regression, storage and query resources across a declared horizon. |
| Growth benefit | Held-out difference between identical expanded libraries with and without qualified operators. |

For each arm record generation, indexing, model calls/tokens, execution, oracle checks, human work, memory and elapsed time. Do not assume tokens and CPU seconds are interchangeable. Report a resource vector and, where useful, a predeclared common cost conversion with sensitivity analysis. Include amortized setup and maintenance as well as online cost. Use matched validation opportunities as a secondary diagnostic, not a substitute for matched total resources.

Report VALIDATED, FALSIFIED, INCONCLUSIVE and NOT_TESTED separately according to [SPEC-005](../specs/SPEC-005-Execution-Validation-and-Evidence-Contract.md). Admission FAIL is not executed falsification. Truncation is not proof that no candidate exists. Preserve every task in the denominator and disclose missing measurements.

## 4. H-001 — Exact imitation as a structural special case

**Type:** conditional proposition, not empirical superiority. **Claims:** C-001–C-005. **Current support:** E1; bounded illustrations EV-001/002/005.

For a complete resolved method M=(S,A,O,B), fix O and the task context. In the pinned role trees let R(x,y) denote SAME, SIBLING or directional DESCENDANT of source x by target y. The structural conjunction is R(S1,S2) AND R(A1,A2) AND R(B1,B2). If all three relations are SAME and every other gate passes, the path is exact imitation. A passing path with at least one changed role is nontrivial transfer.

**Test:** implement the pair predicate in [SPEC-003](../specs/SPEC-003-Hierarchical-Transfer-Kernel.md) and exhaust finite role trees, including missing mappings, incompatible scope, reversed descendant paths, partial bindings and joint failures. Compare to an independently written reference predicate. Require zero discrepancies in the declared conformance suite. Check that an identical tuple with a failed joint constraint is not admitted and that missing mappings remain unresolved.

**Disconfirmation:** a counterexample satisfying all stated premises invalidates the proposition or reveals a specification inconsistency; a runtime discrepancy alone may instead be an implementation defect. No statistical test or biological claim follows.

## 5. H-002 — Useful unstored method discovery

**Claim:** bounded hierarchical transfer can discover useful unstored semantic tuples beyond exact retrieval. **Support:** EV-001–005 illustrate authored candidate spaces; empirical status open.

**Independent variable:** candidate generation strategy. Compare exact imitation/retrieval, generic template reuse, bounded unconstrained substitution, and IBMT hierarchical transfer. Give all arms the same source records, target contracts, allowed operation and validation resources. Include sorted-search, stable identity projection and finite Horn reasoning families. Include tasks where exact reuse is sufficient and tasks where no valid transfer exists.

**Primary endpoint:** paired difference in unstored validated semantic yield versus exact retrieval. Secondary endpoints: task success, cost, coverage against finite exhaustive reference sets and incremental benefit over generic reuse and unconstrained substitution.

**Support:** positive held-out incremental yield above a frozen practical margin; distinguish a useful new applicability tuple from a new algorithm. **Limiting result:** no incremental yield, excessive resource use, or all gains explained by generic parameterization. A favorable comparison to exact retrieval alone does not establish superiority over strong reuse baselines.

## 6. H-003 — Method-relevant hierarchical organization

**Claim:** task-relevant differential trees improve discovery relative to generic hierarchies. **Support:** C-004/005; open.

Construct three organizations over identical native records: generic taxonomy, method-relevant hierarchy and a degree/depth-matched randomized hierarchy. Add native enumeration as a reference. Freeze trees before held-out evaluation; account for construction labor. Keep candidate admission, task constraints, retrieval budget and oracle constant. Include coarse siblings, directional descendants and tasks requiring cross-dimensional compatibility.

**Primary endpoint:** paired semantic yield at matched total resources. Secondary: recall of known valid tuples, rejected candidates, unresolved mappings and build/query cost. Measure yield-versus-budget curves without selecting a favorable budget retrospectively.

**Support:** relevant trees improve yield or achieve noninferior yield with a predeclared cost reduction. **Limiting result:** generic or randomized trees match performance; relevant trees omit useful candidates or cost more than their benefit. Test sensitivity to tree granularity and missing mappings.

## 7. H-004 — Heterogeneous SI–LLM complementarity

**Claim:** independent SI and LLM generation each contribute validated semantic candidates not supplied by the other under a common task contract. **Support:** EV-006 is authored replay, not live evidence.

Run pure SI and live independent LLM generation with frozen input access. Resolve candidate identities using [SPEC-004](../specs/SPEC-004-SI-LLM-Dual-Plane-and-Candidate-Fusion.md). Do not require LLM-only candidates to satisfy the SI tree predicate; require the common task, schema, operation and compatibility gate. Use a common independent oracle. For fully tested bounded pools define V_S and V_L as validated semantic sets. Measure |V_S minus V_L|, |V_L minus V_S| and their intersection. For truncated pools report observed unique contributions and unknown overlap; absence from an untested pool is not proven uniqueness.

**Primary endpoints:** paired task-level unique yield in both directions. Require both to exceed frozen margins for the strong two-sided claim. Report one-sided complementarity if only one direction is supported. Track variant-level differences separately and audit correlated errors.

**Limiting result:** no unique validated semantic contribution, overlap explained by equivalent labels, or complementary results disappear under independent evaluation. Agreement is not proof of truth.

## 8. H-005 — Resource-bounded fusion advantage

**Claim:** heterogeneous fusion improves useful coverage under comparable resources. **Support:** EV-006 mixed replay; open.

Use the six SPEC-004 arms: A exact imitation, B pure SI, C independent LLM, D SI plus exposed LLM contextual evaluator, E independent fusion, F bounded unconstrained substitution. Freeze fusion and scheduling policy (round-robin-v1 as the initial reference), including duplicate handling and variant selection. Charge E for both generators and all resolution work. If total budgets are too small for both generators, record truncation rather than granting extra resources.

**Primary endpoint:** semantic yield of E versus B and C at a predeclared total budget. Secondary: task success, time to first valid, variant diversity, false admissions and cost. Compare against D and F as additional baselines. Use simultaneous comparisons or a predeclared multiplicity correction rather than selecting the weaker baseline after observing results.

**Support:** E exceeds both single-plane arms by the practical margin. **Limiting result:** E expands the raw pool but fails to improve validated yield, or fusion overhead offsets coverage. The existing budget-three replay illustrates exactly this distinction: fusion and SI both validate two variants. Preserve this negative result.

## 9. H-006 — On-demand perspective efficiency

**Claim:** on-demand perspectives reduce organization burden without unacceptable quality loss. **Support:** EV-008 synthetic lifecycle; open.

Compare P0 fixed persistent perspectives, P1 extensive prebuilt perspectives, P2 persistent plus deterministic on-demand rules, P3 persistent plus on-demand LLM, and P4 P3 plus evidence-driven perspective materialization. Use a workload with repeated and rare residuals, shifts in demand and deliberately misleading perspectives. Freeze promotion, retirement and regression policies. Include the costs of discovering and qualifying perspectives, not only querying them.

**Co-primary endpoints:** total organization burden over a declared horizon and task-success noninferiority. Report semantic yield, stale-constraint failures, maintenance and time to first valid. Evaluate both stable and shifted workloads.

**Support:** lower total cost with quality within a frozen noninferiority margin. **Limiting result:** repeated LLM calls, qualification overhead or missed constraints erase savings; quality loss exceeds margin. Positive modeled utility in EXT-002 is not measured savings.

## 10. H-007 — Residual-to-operator qualification

**Claim:** repeated validated residuals can yield reusable transfer operators. **Support:** C-009 and authored candidate operators; open.

Use development episodes from comparator adaptation, identity projection and finite grounding. Record residuals and propose a bounded operator grammar with explicit inputs, preconditions, transformation, output, scope, resource limits and evidence. Compare residual-driven operator proposals to generic templates and direct expert-authored rules. Log all attempted operators, including rejected ones and human intervention. Use [SPEC-006](../specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md) for versioned qualification and rollback.

**Primary endpoint:** proportion of independently proposed operators passing frozen qualification obligations and applying correctly to multiple previously unseen tasks within their declared scope. Report number of attempts, distinct operators, coverage, cost, counterexamples and abstentions. Separate human-authored, assisted and autonomous origin categories.

**Support:** at least the predeclared number of nontrivial reusable operators pass qualification, with no unresolved mandatory obligation. **Limiting result:** operators merely memorize examples, require manual rewriting per task, or fail scope/regression checks. Qualification supports reuse, not yet growth; H-009 tests incremental benefit.

## 11. H-008 — Digital-first method-learning closure

**Claim:** controllable digital domains permit practical method-learning closure without comprehensive physical-world understanding. **Support:** EV-002–004 show local executable ingredients; open.

Build an integrated loop with schema resolution, bounded proposal generation, independent execution and validation, residual recording, and versioned relay. Start with binary search and stable identity tasks, then finite formal reasoning. Include successful, impossible, malformed and budget-limited tasks. Compare direct generic reuse and direct synthesis under matched resources. Log human decisions and distinguish assisted closure from autonomous closure.

**Primary endpoint:** end-to-end closure rate within a frozen resource ceiling. A correct negative outcome may complete the investigation loop but is not a validated method discovery; report positive closure separately. Secondary: five-dimensional readiness (expressibility, transferability, executability, verifiability, relayability), task success and cost.

**Support:** a predeclared practical closure rate on held-out digital tasks with no dependency on general physical-world knowledge. **Limiting result:** repeated manual repair, oracle unavailability or failure to close the loop. This tests feasibility in specified digital domains, not a universal claim that digital learning precedes embodied learning or is always easier. Comparative efficiency versus direct reuse is a separate stronger claim.

## 12. H-009 — Growth of method-learning ability

**Claim:** qualified operators improve future method-learning ability beyond knowledge accumulation. **Support:** research rationale E0–E1; no growth evidence yet.

| Arm | Library | Operator access |
|---|---|---|
| A | Original frozen library | No learned operators |
| B | Expanded frozen library | No learned operators |
| C | Exactly the same expanded library as B | Qualified operators |

All arms retain the same generic reuse mechanisms, target task access, base engine, oracle and evaluation budgets. Operators are learned or authored and qualified only on development/qualification families. Record their creation cost and origin; do not claim autonomous learning for authored operators. Add a matched generic-rule ablation where feasible. Freeze the expanded library before evaluation and prevent operator outputs from being preloaded as target solutions in C alone.

**Primary contrast:** C minus B in held-out semantic yield at matched resources. B minus A measures the effect of knowledge expansion. Secondary: task success, time to first valid, cost including amortized qualification, and transfer to new families. Use repeated learning rounds with fresh held-out families to test sustained growth; a single positive contrast establishes only a local incremental effect.

**Support:** C exceeds B by the frozen practical margin with no mandatory safety or correctness regression. **Limiting result:** C matches or underperforms B, benefits vanish after accounting for costs, or gains reflect leaked target knowledge. Do not infer general intelligence from a favorable local result.

## 13. H-010 — Domain-plugin extensibility

**Claim:** domain plugins can extend the kernel without incompatible changes to its core semantics. **Support:** C-014 and EV-011 symbolic readiness; open.

Freeze the Subject-SOS schema, fixed-operation admission semantics, evidence envelope and residual interfaces. Implement plugins for search, identity projection and finite reasoning; reserve one new domain family for an extension trial. Compare plugin-based integration with direct domain-specific implementation. Record core changes, plugin-specific code, adapter effort, conformance regressions and closure rate. Domain-specific oracles and joint constraints are expected; changing the meaning of SAME, UNKNOWN or VALIDATED is not a plugin-only extension.

**Primary endpoints:** unchanged core conformance and successful closure in the new declared domain. Secondary: integration effort and reuse of qualified operators. **Support:** the plugin satisfies frozen interface obligations without semantic rewrites, and the new domain reaches its predeclared closure target. **Limiting result:** incompatible core changes or persistent closure failure. Symbolic robotics is a separate tier; physical claims require independent physical evidence and authorization under [EXT-005](../extensions/EXT-005-From-Digital-Method-Learning-to-Embodied-Intelligence.md).

## 14. Statistical and decision protocol

Before confirmatory execution, register task population, split hashes, arms, primary endpoints, resource ceilings, practical margins, sample size, analysis and exclusion rules. Suggested pilot design: three digital families with ten tasks each, plus a separately frozen qualification set; this is an engineering pilot, not a powered confirmatory study. Use pilot variance and task-family dependence to plan confirmatory sample size. Example planning margins (not adopted thresholds): +0.10 validated semantic keys per task for yield, 5 percentage points for task-success noninferiority, and 15% reduction for organization cost. Replace or explicitly adopt these before collecting confirmatory data.

Use paired task-level contrasts and family-aware uncertainty intervals. Where enough independent families exist, use cluster bootstrap or a suitable hierarchical model; with few families report descriptive family-level results and avoid falsely precise inference. For stochastic arms aggregate repeated runs within tasks before paired analysis or model the nesting explicitly. Report effect sizes and intervals, not p-values alone. Predeclare multiplicity handling for confirmatory contrasts (e.g., Holm correction across the chosen family of tests).

A positive superiority decision requires the lower confidence bound to exceed the practical margin; a noninferiority decision requires the lower bound on quality difference to exceed the negative margin. A result whose interval crosses the decision threshold is inconclusive. Evidence of negligible benefit requires a suitable equivalence margin and sufficiently narrow interval, not merely a nonsignificant test. Hard conformance and safety failures are reported independently and cannot be averaged away.

## 15. Experiment manifest and evidence record

Illustrative research manifest (not a normative SPEC schema or completed registration):

```yaml
experiment_id: IBMT-H009-PILOT-001
hypothesis: H-009
status: proposed
primary_contrast: C_minus_B
primary_endpoint: unstored_validated_semantic_keys_per_task
library_B_C: same_frozen_snapshot_required
operator_qualification: separate_from_held_out
split_hash: null
resource_ceiling: null
practical_margin: null
sample_size: null
analysis_plan: paired_task_level_family_aware
oracle_ref: null
```

Null values are explicit unresolved planning fields; the manifest is not ready for confirmatory execution. Each completed run should link task, arm, seed, snapshot, generator exposure, candidate keys and variants, oracle and validation plan, raw observations, resource ledger, verdicts, counterexamples, stopping reason and evidence envelope. Publish a summary plus machine-readable records sufficient to reproduce the reported metrics, subject to privacy and licensing constraints.

## 16. Validation sequence and explicit leftovers

| Stage | Hypotheses | Exit obligation |
|---|---|---|
| 0 — Conformance | H-001 | Schema, tree and kernel checks pass |
| 1 — Pure SI | H-002, H-003 | Bounded discovery and reference comparisons |
| 2 — Digital closure | H-008 | Integrated execution/evidence/relay loop |
| 3 — Hybrid | H-004, H-005 | Live independent generation and matched-resource comparison |
| 4 — Growth | H-006, H-007, H-009 | Qualified perspectives/operators and same-library ablation |
| 5 — Extension | H-010 | New-domain plugin conformance and scoped closure |

The order is a proposed dependency-aware roadmap, not a commitment to complete every stage in one release. Full operation synthesis, distributed Mountain-Echo, learned scoring and physical robotics remain separate extension experiments. Related-work coverage, benchmark construction, independent replication and actual statistical power calculations remain open. See [MVP-VALIDATION-ROADMAP](MVP-VALIDATION-ROADMAP.md), [OPEN-QUESTIONS](OPEN-QUESTIONS.md), [BASELINES-AND-RELATED-WORK](BASELINES-AND-RELATED-WORK.md), [STRUCTURAL-CLAIMS-REGISTRY](STRUCTURAL-CLAIMS-REGISTRY.md) and [OPEN-RESIDUALS-AND-RELAY](OPEN-RESIDUALS-AND-RELAY.md). Planned companion links must be checked before release.

The decisive research question is not whether IBMT can produce another favorable illustration, but whether a controlled, reproducible system becomes better at discovering and validating methods on unseen tasks. Negative and inconclusive results are legitimate outcomes and should be preserved as resources for structural relay.
