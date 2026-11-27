# IBMT — Baselines and Related Work

**Research Project No. 100 · v0.1.0 · Sizhe Tan & GPT-Obot**  
**Status:** preliminary literature positioning and prospective experimental protocol; not a systematic review or a report of comparative results.  
**Research initiation:** 2026-11-26 · **License:** Apache-2.0 (repository materials).

## 1. Purpose and scientific boundary

Imitation-Based Method Transfer (IBMT) investigates how explicit method records, directional hierarchical relations, compatibility contracts, independent validation and structural relay may jointly support growing method-learning ability. The program begins with a fixed-operation kernel in controllable digital environments. Its broader vision includes heterogeneous SI–LLM discovery, evolving organizational planes and learned transfer operators.

None of these ingredients should be presumed unprecedented in isolation. Analogy, case adaptation, program abstraction, learning from demonstration and learning to learn have substantial intellectual histories. The research question is whether the proposed organization of these mechanisms yields measurable benefits under clearly specified conditions.

This document distinguishes intellectual precedents, executable comparison baselines and future integration opportunities. A reference is not an endorsement of IBMT; an architectural distinction is not evidence of superiority. No baseline performance numbers are asserted here.

## 2. Comparison object and terminology

Let a canonical method record be `M = (S, A, O, B)` with subject, initial state, operation and resulting state. In the initial kernel, the operation contract is fixed, and the target differs through admitted subject/state relations. Exact canonical identity is the imitation special case. Sibling and descendant relations are directional discovery constraints, not proofs of substitutability.

A **semantic method** is counted using the frozen semantic key and task context established by the specifications. An implementation variant is counted separately. An unstored tuple is novel relative to a pinned library only; it is not necessarily a new algorithm, a new scientific result or even a new abstraction. Generic instantiation must be explicitly distinguished from method discovery.

A **transfer operator** is a reusable transformation with preconditions, output obligations, scope and evidence. An authored operator is not an autonomously learned operator. A qualified operator may still fail outside its validated scope.

## 3. Analogical reasoning and derivational transfer

Gentner's structure-mapping theory [R1] emphasizes relational alignment rather than merely matching object attributes. The Structure-Mapping Engine [R2] provides a computational precedent for mapping relational representations. Derivational analogy [R3] is especially relevant because it transfers aspects of a prior solution derivation rather than simply copying a final answer.

IBMT's first kernel deliberately uses a narrower search grammar: role-specific relations in pinned hierarchies, a fixed operation, and joint compatibility predicates. This restriction is an engineering choice, not a claim that unrestricted analogy is unnecessary. Relational analogy may discover correspondences that a single-parent hierarchy cannot represent. Conversely, a bounded hierarchy may make some candidate retrieval and provenance obligations easier to implement.

**Comparison:** construct a common symbolic representation, give both approaches access to the same source cases and target information, then compare admitted proposals, validated outcomes, mapping cost and failure localization. A simplified relational matcher must be labeled as a proxy, not as the full Structure-Mapping Engine. Derivation traces should be retained where available.

## 4. Case-based reasoning and adaptive planning

Case-based reasoning (CBR) already addresses reuse of previous problem-solving experiences. Aamodt and Plaza [R4] describe a family of approaches involving retrieval, reuse, revision and retention. Consequently, a discover–execute–validate–retain loop by itself cannot establish IBMT novelty.

The prospective IBMT distinction is its explicit four-role method identity, directional relation witnesses, three-valued admission, scoped validation, and separation of stored methods from qualified operators that alter future discovery. CBR can also support rich adaptation knowledge and learning; this distinction must be tested against strong adaptation-enabled implementations, not a nearest-neighbor strawman.

**Comparison:** use nearest-case retrieval with deterministic adaptation, then an adaptation-enabled CBR variant with the same evidence and retention opportunities. Record adaptation-rule authoring cost and case-index maintenance. Test tasks where the nearest surface match is incompatible and less obvious cases are useful.

## 5. Imitation learning and learning from demonstration

Imitation learning and robot learning from demonstration [R5, R6] are relevant precedents for acquiring behaviors from examples. They encompass generalization beyond literal replication. IBMT uses the term imitation more narrowly for an exact canonical method relation in its initial formal model. This is a local definition, not a proposed universal definition of animal imitation or a cognitive developmental law.

A learned policy, a demonstrated trajectory and an explicit method contract are different objects. A demonstration learner may generalize successfully without emitting a Subject-SOS record. Comparison must therefore occur at the level of common task outcomes and costs, not by penalizing a policy for lacking IBMT-specific representations.

**Comparison:** in later simulated control tasks, compare replay, a demonstration-trained policy and a contract-guided transfer system under matched observations and demonstration access. Measure success, intervention, robustness and safety violations. Do not infer physical effectiveness from symbolic grasp or jumping examples.

## 6. Transfer learning, meta-learning and continual learning

Transfer learning [R7] studies reuse of knowledge from source settings to target settings. It is not restricted to parameter copying. Meta-learning [R8] investigates mechanisms that improve adaptation across tasks. Continual learning [R9] is relevant to retained knowledge, interference and stability across learning episodes.

IBMT focuses on explicit, inspectable method records and transformations. The possible advantage is a testable hypothesis concerning evidence, bounded discovery and reusable method transformations. Neural or hybrid systems may learn analogous capabilities implicitly or explicitly. The comparison must not assume that parameter learning and method learning are mutually exclusive.

**Comparison:** where a trainable model and sufficient task families exist, compare training from scratch, pretrained transfer, and a meta-learning adaptation baseline using matched target data and reported pretraining assumptions. For the digital MVP, direct generic reuse and operator ablations are more tractable; they do not replace future comparisons with learned adaptation systems.

## 7. Program synthesis, inductive programming and library learning

Program synthesis constructs implementations satisfying specifications, examples or other constraints. Syntax-guided synthesis [R10] is a relevant precedent for bounded grammar search. DreamCoder [R11] is particularly important because it learns reusable program abstractions and search guidance across tasks. Learning useful abstractions from previous solutions is therefore not a unique IBMT claim.

IBMT can use synthesis as an execution plugin or independent proposal generator. Its transfer grammar and candidate operators should be compared with a competent generic synthesis and library-learning baseline. Preserve the distinction between a method contract and a program realizing that contract.

**Comparison:** use the same DSL, primitives, task specification, independent oracle and search budget. Compare enumeration, grammar-guided synthesis, generic library reuse and learned-library synthesis where feasible. Report both cost of learning the library and amortized deployment cost. A restricted enumerator is not a replication of DreamCoder.

## 8. Planning, hierarchical abstraction and formal contracts

Hierarchical task-network planning [R12] and established precondition/effect planning traditions provide precedents for decomposing tasks into executable actions. Design by Contract [R13] supplies an important precedent for explicit obligations; refinement and substitutability are not established simply through type or taxonomy proximity.

IBMT's initial fixed-operation scope is intentionally smaller than general planning. EXT-001 expands toward operation transformation and composition, where intermediate-state compatibility and side effects become explicit obligations. TaskGraph-to-ActionGraph planning should reuse established planning techniques wherever possible.

**Comparison:** for composition tasks, use a bounded planner with the same actions and preconditions, plus a contract-aware adapter baseline. Give both access to the same goal and environmental facts. Compare valid plans, cost, failure explanations and robustness to changed constraints. Unknown facts must not be silently interpreted as true.

## 9. LLM-assisted reasoning and heterogeneous discovery

LLMs can propose code, analogies, candidate transformations and critiques. Tool-assisted reasoning such as ReAct [R14] is a relevant reference point for combining model reasoning with external actions. The proposed SI–LLM separation is an experimental design: independent generation from a common task, followed by explicit resolution and fusion; contextual evaluation is a separate, exposed role.

Agreement does not establish truth or probabilistic independence. Diversity of outputs is not necessarily diversity of underlying reasoning. An LLM-only baseline must receive a competent prompt, equivalent source access, and the same independent validation opportunity. Report model snapshot, prompts, decoding settings, retries, token use and tool access. Never treat synthetic replay as live LLM evidence.

## 10. Cross-cutting comparison matrix

| Research family | Shared resource | IBMT question | Strong comparator |
|---|---|---|---|
| Analogy | Relational transfer | Value of bounded directional witnesses | Relational mapping and adaptation |
| CBR | Experience reuse | Value of explicit contracts and operators | Adaptation-enabled CBR |
| Imitation | Demonstrated behavior | Transfer of explicit method obligations | Generalizing demonstration learner |
| Transfer/meta-learning | Cross-task adaptation | Incremental value of explicit transformations | Learned adaptation |
| Synthesis | Candidate program generation | Value of structured retrieval and learned operators | Grammar and library learning |
| Planning | Preconditions and effects | Compatibility-aware transfer and composition | Contract-aware planner |
| LLM agents | Contextual discovery | Independent structural and generative complementarity | Tool-assisted LLM |

The table describes research questions, not verified advantages.

## 11. First-stage executable baseline registry

These identifiers preserve the A–F group mapping of SPEC-004. All groups are prospective live comparisons; EX-006 is an authored replay fixture, not their measured performance.

| ID | Baseline | Definition |
|---|---|---|
| A | Exact imitation | Reuse only a canonical exact source match; abstain if absent |
| B | Pure SI | Fixed-operation hierarchical kernel, pinned organization |
| C | Independent LLM | Same task and permitted source information; no B outputs |
| D | SI + LLM evaluator | B proposals with contextual evaluation and explicitly recorded probes |
| E | Independent fusion | B and C independently generated, then canonical resolution and bounded fusion |
| F | Bounded substitution | Same finite role domains and fixed operation, no hierarchy preference; common compatibility and validation |

Additional baselines: G = generic parameterized implementation reuse; H = competent case retrieval plus adaptation; I = bounded grammar synthesis. J = native enumeration versus method-relevant hierarchy, generic hierarchy and randomized hierarchy controls. K = learned-library synthesis where a suitable common DSL exists. These additional IDs are proposed for research bookkeeping and do not modify SPEC-004.

## 12. Fairness and resource accounting

Freeze tasks, source library, canonicalization rules, operation contracts, oracle, execution environment and task-family split before evaluation. Match information access and permitted task-specific adaptation. Track unknown and rejected candidates as well as accepted ones; preserve abstentions and incomplete runs.

Use two complementary budget regimes: equal downstream validation opportunities (measures proposal usefulness) and equal end-to-end resource envelopes (measures system efficiency). Report resource vectors: generation time, tokens, deterministic work units, validation calls, wall time, human labor, index construction and maintenance. Do not convert heterogeneous work units into a single cost without publishing the conversion and sensitivity analysis. Distinguish cold-start from amortized costs. For fusion charge both generators, all resolution and deduplication, and evaluator work.

Compare deterministic methods over identical task instances; use multiple predeclared seeds for stochastic methods. Report paired task-level differences and uncertainty intervals. Avoid selecting a baseline after seeing held-out results. Tune comparators on development data only.

## 13. Digital-first task families and adversarial controls

- Binary search (EX-002): compare ordinary generic comparator-based reuse with hierarchical transfer; include duplicates, empty inputs, invalid order and comparator inconsistency. A generic implementation may already solve the entire task family.
- Stable deduplication (EX-003, EX-006): compare identity-projection templates, synthesis, retrieval and heterogeneous generation; distinguish first-occurrence behavior from sorted output and incomplete keys.
- Finite Horn reasoning (EX-004): compare direct grounding and established forward chaining against transferred methods; use an independent finite oracle and certificate checks.
- Symbolic embodied tasks (EX-001, EX-005, EXT-005): compare fixed rules and constraint-aware planning; explicitly limit evidence to a symbolic model until physical evaluation exists.

Include tasks with no valid transfer, missing facts, incompatible siblings, misleading hierarchy proximity, duplicated source evidence and budget exhaustion. Include cases intentionally solved by a simple baseline. Reference coverage is only measurable where a reference solution space is defined; otherwise report observed yield, not total recall.

## 14. Growth experiment: the decisive ablation

For H-007 and H-009, use three frozen configurations:

- Growth-A: original method library, no new operators.
- Growth-B: expanded library containing the same validated episodes and methods as Growth-C, no new operators.
- Growth-C: identical expanded library plus qualified transfer operators.

Use the same held-out task families and comparable end-to-end budgets. B minus A estimates the contribution of knowledge accumulation under the controlled design. C minus B estimates the incremental operator contribution. Also compare against a generic-template or library-learning system with comparable development resources. Record differences in representation and training access rather than claiming perfect equivalence.

Operators learned or selected using a held-out task cannot be tested on that same task as unseen evidence. To investigate sustained growth, repeat qualification on new development episodes and evaluate successive frozen snapshots on untouched task families. Negative, null and mixed results must be retained. An operator that improves implementation-variant yield without improving semantic-method yield may still be useful, but supports a different claim.

## 15. Internal research lineage and staged implementation

IBMT draws on MET and DGML-IFL for method learning and iterative falsification; RP-002 for constrained generative grammar; RP-003 for question servo and planning; MES-SI and Multi-Plane Organizational Intelligence for alternative organization; CEVI for contextual equivalence; UTN for identity and localization; CDE for constrained structural evolution. These are internal research relationships, not independent corroboration. Repository titles and external cross-links should be verified before publication.

Implementation sequence: (1) exact reuse, generic reuse, bounded substitution and pure SI; (2) adaptation-enabled CBR and grammar synthesis; (3) live SI–LLM comparisons; (4) qualified operator growth ablations and learned-library comparisons; (5) simulated and independently authorized embodied studies. A small team should complete the first digital closure before expanding the benchmark suite. Preserve deferred comparisons as explicit research leftovers.

## 16. Selected reference map

The following is a selective starting bibliography. R1, R2 and the R4 paper text were checked against accessible web results during preparation; the R5 bibliographic record was also located. Other entries are established bibliographic leads, not individually verified in this session. A full-text review and metadata verification remain release tasks. No systematic search or priority determination is claimed.

- **R1** Gentner, D. (1983). Structure-mapping: A theoretical framework for analogy. *Cognitive Science*, 7(2), 155–170. https://doi.org/10.1207/s15516709cog0702_3
- **R2** Falkenhainer, B., Forbus, K. D., & Gentner, D. (1986). The Structure-Mapping Engine. *AAAI-86*. https://cdn.aaai.org/AAAI/1986/AAAI86-045.pdf
- **R3** Carbonell, J. G. (1986). Derivational analogy: A theory of reconstructive problem solving and expertise acquisition. In *Machine Learning: An Artificial Intelligence Approach*, Vol. II. Bibliographic lead.
- **R4** Aamodt, A., & Plaza, E. (1994). Case-based reasoning: Foundational issues, methodological variations, and system approaches. *AI Communications*, 7(1), 39–59. https://oak.conncoll.edu/parker/com316/papers/CBR.pdf
- **R5** Hussein, A., Gaber, M. M., Elyan, E., & Jayne, C. (2017). Imitation learning: A survey of learning methods. *ACM Computing Surveys*. https://doi.org/10.1145/3054912
- **R6** Argall, B. D., Chernova, S., Veloso, M., & Browning, B. (2009). A survey of robot learning from demonstration. *Robotics and Autonomous Systems*. https://doi.org/10.1016/j.robot.2008.10.024
- **R7** Pan, S. J., & Yang, Q. (2010). A survey on transfer learning. *IEEE Transactions on Knowledge and Data Engineering*. https://doi.org/10.1109/TKDE.2009.191
- **R8** Finn, C., Abbeel, P., & Levine, S. (2017). Model-agnostic meta-learning for fast adaptation of deep networks. *ICML*. https://proceedings.mlr.press/v70/finn17a.html
- **R9** Kirkpatrick, J., et al. (2017). Overcoming catastrophic forgetting in neural networks. *PNAS*. https://doi.org/10.1073/pnas.1611835114
- **R10** Alur, R., et al. (2013). Syntax-guided synthesis. *FMCAD*. https://doi.org/10.1109/FMCAD.2013.6679385
- **R11** Ellis, K., et al. (2021). DreamCoder: Bootstrapping inductive program synthesis with wake-sleep library learning. *PLDI*. https://doi.org/10.1145/3453483.3454080
- **R12** Erol, K., Hendler, J., & Nau, D. S. (1994). HTN planning: Complexity and expressivity. *AAAI*. Bibliographic lead.
- **R13** Meyer, B. (1992). Applying “Design by Contract”. *Computer*, 25(10). https://doi.org/10.1109/2.161279
- **R14** Yao, S., et al. (2023). ReAct: Synergizing reasoning and acting in language models. *ICLR*. https://arxiv.org/abs/2210.03629

## 17. Evidence status, open residuals and relay invitation

No external baseline has been implemented or benchmarked as part of this document. The existing executable fixtures establish limited behavior of authored examples, not comparative superiority. Outstanding work includes systematic literature searching, source and license checks, reproducible baseline implementations, oracle review, budget calibration, statistical planning and independent replication. Potential overlap with other work should trigger refinement or withdrawal of novelty claims.

See [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](TESTABLE-HYPOTHESES.md), [Open Questions](OPEN-QUESTIONS.md), [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md), [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md), and [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md). For contracts see [SPEC-003](../specs/SPEC-003-Hierarchical-Transfer-Kernel.md), [SPEC-004](../specs/SPEC-004-SI-LLM-Dual-Plane-and-Candidate-Fusion.md), [SPEC-005](../specs/SPEC-005-Execution-Validation-and-Evidence-Contract.md) and [SPEC-006](../specs/SPEC-006-Transfer-Residual-and-Structural-Relay.md). Some links target planned repository files.

**Research principle:** The strongest baseline is an intelligence resource, not an adversary. Where an established method already solves the problem, reuse it. Where a controlled comparison exposes a remaining structural gap, preserve that gap as a research opportunity. The ultimate question is whether a system learns to discover and validate methods more effectively, not whether it can rename familiar techniques.
