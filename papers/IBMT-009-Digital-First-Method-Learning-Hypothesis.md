# IBMT-009 — Digital-First Method Learning Hypothesis

## A Research Strategy for Growing Method Intelligence in Controllable, Executable, and Verifiable Worlds

| Metadata | Value |
|---|---|
| Research program | Imitation-Based Method Transfer (IBMT) |
| Authors | Sizhe Tan & GPT-Obot |
| Research project | No. 100 |
| Version | v0.1.0 |
| Initiated | 2026-11-26 |
| Status | Research hypothesis and specification-first engineering proposal |
| License | Apache-2.0 |

## Abstract

Must artificial intelligence acquire a comprehensive understanding of the physical world before it can learn how to discover, transfer, and improve methods? This paper proposes a narrower and experimentally accessible alternative: initial breakthroughs in method learning may emerge within controllable, executable, and verifiable digital environments. Digital computation, software engineering, and formal reasoning offer bounded environments in which method proposals can be expressed, executed, independently tested, falsified, and archived. These properties may enable a learning loop whose accumulated products are not merely solutions but reusable operators for discovering further solutions.

The Digital-First Method Learning Hypothesis is developed within IBMT, which begins with imitation and controlled relaxation of equivalence constraints. A fixed-operation hierarchical transfer kernel provides the first proposal-generation mechanism; heterogeneous SI–LLM proposal generation extends discovery coverage; and validated transfer episodes may support the formation of reusable CCC and MDT structures. The paper separates proposal generation from execution, validation, and structural learning, establishes comparative experiments and falsification criteria, and outlines a resource-conscious roadmap. Digital-first is a sequencing strategy, not a claim that embodiment is unnecessary for general intelligence. No empirical performance advantage is claimed in this release.

**Keywords:** method learning, digital-first, imitation, method transfer, structural intelligence, executable verification, residual localization, meta-learning, collective learning.

## 1. The strategic question

The difficulty of learning methods is frequently entangled with the difficulty of understanding the world in which those methods operate. A robot must contend with perception, uncertain physical dynamics, control, safety, and changing environments. A person learning a social method must contend with subjective goals and incomplete evidence. These are genuine research problems, but they need not all be solved simultaneously to investigate the mechanisms of method learning.

Consider a program that transfers a search algorithm from one ordered representation to another. Its operation can be specified, its preconditions checked, its implementation executed, and its output compared with an independent oracle. The environment is not necessarily simple, but the relevant boundary can be made explicit.

The strategic question is therefore not whether digital worlds are sufficient for all intelligence. It is whether a bounded digital world is sufficient for demonstrating a meaningful local increase in the ability to learn methods.

## 2. Research declaration

> Intelligence does not necessarily need to begin with advanced method generation. It may begin with imitation, proceed through controlled relaxation of equivalence constraints, accumulate validated transfer experiences, and gradually transform these experiences into reusable operators for further method learning.
>
> Method learning need not wait for a complete understanding of the physical world. Its initial breakthroughs may emerge within controllable, executable, and verifiable digital environments.
>
> The long-term objective is not merely to accumulate more methods, but to develop structural mechanisms through which the ability to discover, generate, validate, and transfer methods can itself grow.

This declaration contains a constructive design proposal and empirical hypotheses. The first does not establish the latter. In particular, a working transfer kernel does not by itself demonstrate growing method intelligence.

## 3. Digital-first is not digital-only

Digital-first means selecting initial research environments according to the cost and quality of closing the method-learning loop. It does not mean that digital representations capture all relevant aspects of reality, that physical intelligence is reducible to software, or that successful digital transfer automatically generalizes to embodied tasks.

A digital environment may itself be difficult to verify: distributed systems, open-ended software requirements, stochastic simulations, and adversarial programs can have incomplete or expensive oracles. Conversely, a carefully instrumented physical experiment can have excellent closure properties. The operative distinction is closure readiness, not the mere presence of a computer.

The hypothesis is existential and local: there may be at least one nontrivial digital task family in which reusable method-learning capability can grow under bounded resources. Generality across families is a subsequent and stronger claim.

## 4. Digital biomimetics as a discovery source

Animal behavior provides inspiration for imitation, adaptation, transfer, and the progressive reuse of acquired capabilities. A cat jumping between different surfaces suggests a distinction between reproducing an operation and adapting its subject, initial state, or destination.

IBMT abstracts that distinction without claiming that a cat internally implements a differential tree, a Subject-SOS record, or any particular computational algorithm. Biological inspiration supplies candidate research questions. Digital experimentation supplies an independent route to evaluating the proposed mechanisms.

This separation allows researchers to investigate bio-inspired ideas without requiring a complete model of animal cognition or a physical robot at the first stage. It also preserves a later opportunity for neuroscience and embodied intelligence to challenge the abstraction.

## 5. From imitation to a bounded transfer kernel

The native method representation is:

```text
Subject : StateA --Operation--> StateB
M = (S, A, O, B)
```

Operation is mandatory. Partial knowledge may contain at least one meaningful constraint among S, A, and B; a partial record is not automatically an executable method. The initial transfer kernel operates on fully resolved candidate bindings.

For source M1 and candidate M2, define:

```text
R_T(x,y) = Same(x,y) OR Sibling(x,y) OR Descendant(y,x)
H(M1,M2) = (O1 = O2)
           AND R_S(S1,S2)
           AND R_A(A1,A2)
           AND R_B(B1,B2)
```

Here Same denotes canonical identity, Sibling denotes distinct nodes sharing an immediate parent, and Descendant denotes a proper descendant in the target direction. Relations are evaluated against versioned, method-relevant trees. Missing fields do not become wildcards. All identical bindings constitute imitation at this representation level; a changed binding can constitute a nontrivial structural transfer.

The predicate admits a proposal, not a proven method. A candidate may satisfy every tree relation and still fail because of cross-dimensional incompatibility. This limitation is intentional: it creates an observable residual for the learning loop rather than hiding uncertainty inside the kernel.

See [IBMT-005](IBMT-005-Hierarchical-Method-Transfer-MVP-Algorithm.md) for the algorithmic foundation.

## 6. Why digital closure matters

A useful learning environment provides more than a place to generate answers. It provides a mechanism for distinguishing success from failure and preserving what has been learned.

Following [IBMT-008](IBMT-008-Method-Learning-Closure-and-Domain-Boundaries.md), define a diagnostic vector:

```text
CR = (E, T, X, V, R)
E: Expressibility
T: Transferability
X: Executability
V: Verifiability
R: Relayability
```

These dimensions should initially be recorded separately rather than collapsed into a weighted score. A task with excellent expressibility and poor verifiability remains a poor first experiment for demonstrating validated learning. A task with a reliable oracle but no reusable evidence representation may demonstrate problem solving without demonstrating learning.

Digital environments can make several dimensions favorable at once: explicit types and contracts, reproducible execution, controlled perturbations, automated tests, and versioned archives. These are potential advantages, not guarantees. The choice of domain must be justified by actual closure conditions.

## 7. The learning loop

![Digital-first method learning roadmap](../figures/Fig-009-Digital-First-Method-Learning-Roadmap.png)

```mermaid
flowchart TD
    A[Bounded digital task] --> B[Retrieve source methods]
    B --> C[Generate transfer proposals]
    C --> D[Implement under domain contract]
    D --> E[Independent execution and validation]
    E --> F[Archive positive and negative evidence]
    F --> G[Localize residuals]
    G --> H[Propose reusable structural operators]
    H --> I[Validate operators on separate tasks]
    I --> J[Versioned method and operator libraries]
    J --> B
```

The loop contains two distinct validation levels. First, the transferred method must satisfy the target task contract. Second, an operator abstracted from transfer episodes must demonstrate reuse value on tasks not used to construct it. The second level is indispensable for a claim of growing method intelligence.

A failed attempt may provide negative closure if a reproducible counterexample establishes a boundary. A timeout, missing oracle, or ambiguous requirement is unresolved evidence, not proof of failure.

## 8. Three initial digital laboratories

### 8.1 Algorithmic computation

Begin with bounded search, ordering, or transformation tasks. Use reference implementations, exhaustive small inputs, property-based tests, and complexity instrumentation. A transfer episode can isolate the difference between a source method and a target contract.

### 8.2 AI coding

Transfer implementation patterns, testing methods, or constrained refactoring procedures between small repositories. Freeze the source and target snapshots, execute in isolated environments, and use tests that the proposal generator cannot modify. Record compilation, behavioral, security, and resource constraints separately.

A passing test suite is evidence only within its coverage. It does not establish unrestricted program correctness. The generated patch must not be allowed to weaken the acceptance tests or alter the evaluator.

### 8.3 Formal reasoning

Transfer proof strategies between bounded theorem families. A proof checker can establish the validity of a submitted proof relative to its formal assumptions. This is particularly attractive because proof discovery and proof verification can be separated.

Proof-checker acceptance does not establish that the formal statement captures the intended informal problem. Formalization errors and tactic-search cost remain residuals. A tactic already available in a library is a baseline, not automatically a newly learned method.

## 9. Worked design: binary search transfer

Let the source be a lower-bound search over sorted integers. The target family contains sorted timestamps, strings under a specified collation, and floating-point values under an explicitly defined ordering policy.

The operation identity is the versioned lower-bound contract: return the first index at which the element is not less than the query under the supplied ordering. The initial and final states encode the ordered sequence and the result partition. A target candidate must preserve the contract rather than merely reuse the name binary search.

| Case | Required condition | Independent evidence |
|---|---|---|
| Integer imitation | Same contract and representation | Linear reference scan |
| Timestamp transfer | Consistent chronological ordering | Reference scan over normalized timestamps |
| String transfer | Fixed collation shared by sorting and search | Reference scan using that collation |
| Floating-point transfer | Explicit treatment of NaN and ordering | Reference oracle under declared policy |
| Unsorted input | Violates precondition | Rejection or recorded contract violation |
| Duplicate values | First qualifying index required | Exhaustive small cases |
| Empty sequence | Return zero | Boundary test |

A naive transfer may change the data type but omit comparator consistency. A counterexample can expose the omission. A candidate operator may then express a reusable requirement: whenever an ordered-search method is transferred, preserve the ordering relation across preparation, execution, and verification.

The operator is not validated merely because it repairs the example that motivated it. Evaluate it on separate ordered-search tasks and, later, on other ordering-dependent algorithms. If the original generic implementation already supports all target cases, record ordinary reuse rather than claiming a novel algorithm. The research target is improved transfer capability, not rediscovery of a familiar programming abstraction.

## 10. Domain plugins and the common kernel

The common kernel handles method records, structural admission, candidate provenance, and transfer evidence interfaces. A domain plugin handles the semantics needed to instantiate and evaluate a proposal.

A minimal conceptual interface is:

```text
normalize(task, source_method) -> canonical bindings
instantiate(proposal, task) -> executable artifact | blocked
execute(artifact, environment, budget) -> execution record
verify(execution_record, frozen_contract) -> verdict + evidence
localize(verdict, proposal, context) -> residual records
```

The plugin is not a universal semantic solver. It may contain substantial domain-specific intelligence. Its cost must be measured rather than hidden in claims about the common kernel. If every new task family requires rewriting the transfer kernel, the universal-kernel hypothesis is weakened. If only the plugin changes, that supports modularity but does not by itself prove general intelligence.

## 11. Heterogeneous SI–LLM discovery

Digital-first does not require excluding LLMs. An LLM may generate useful adaptations, identify missing perspectives, or suggest implementations. IBMT distinguishes an LLM contextual evaluator from an independent LLM proposal provider.

For comparative experiments, SI and LLM proposal generators receive the same task and operation contract. The independent LLM generator does not see the SI candidate list before committing its own proposals. Candidate fusion preserves source provenance, structural admission status, and unresolved conflicts.

LLM-only candidates that satisfy the common task schema and operation contract may enter the hybrid validation queue even when the SI tree predicate rejects them. They do not retroactively become SI-admitted candidates. Agreement is not proof; both planes can share errors. Independent execution and verification remain the authority for the scoped verdict.

The resulting differences can expose missing tree relations, missing constraints, or useful on-demand perspectives. Persisting these structures requires evidence of reuse value, not merely a persuasive explanation.

## 12. From method accumulation to method-learning capability

Three distinct artifacts must be separated:

1. A validated method solves a scoped task.
2. A transfer episode records the source, target, proposal, execution, verdict, and residuals.
3. A reusable transfer operator changes how future proposals are generated, constrained, or validated.

CCC and MDT provide candidate structural mechanisms for organizing dependencies and differential relationships. Their IBMT-specific interfaces are discussed in [IBMT-007](IBMT-007-Growing-Transfer-Intelligence-CCC-and-MDT.md). Their automatic emergence remains a research question.

A growing library may improve performance through exact retrieval alone. That is valuable, but it is not sufficient evidence of improved method learning. The stronger claim requires demonstrating that operators learned from earlier episodes improve performance on genuinely held-out transfers, beyond what the same method library and compute budget achieve without those operators.

## 13. Operational definition of a local breakthrough

A local breakthrough is defined here as a reproducible improvement in the ability to produce validated, previously unstored transfer solutions on a bounded held-out task family, attributable to accumulated reusable transfer structures rather than merely increased retrieval coverage or resources.

The experiment must report the task distribution, source library, tree version, operator version, oracle, compute and human effort, and uncertainty. Useful measures include validated coverage, unique validated candidates, validation cost per success, time to first validated proposal, and negative evidence localization quality.

A meaningful improvement threshold should be fixed before the held-out evaluation. No universal numerical threshold is imposed by this paper. The criterion is deliberately narrower than AGI, autonomous scientific discovery, or unrestricted self-improvement.

## 14. Comparative experimental design

Use a frozen source library, a development task partition, and a separate held-out partition. Group near-duplicate tasks and templates before splitting to reduce leakage. Record all manually authored trees and operators as research inputs.

| Arm | Mechanism | Main comparison |
|---|---|---|
| A | Exact imitation/retrieval | Minimal baseline |
| B | Unconstrained substitution | Value of structural constraints |
| C | Fixed-operation SI kernel | Pure structural transfer |
| D | Independent LLM generation | Implicit method intelligence |
| E | SI with LLM contextual evaluation | Value of evaluator role |
| F | Independent SI–LLM fusion | Complementary proposal coverage |
| G | Same generator plus learned operators | Incremental method-learning capability |

For the operator comparison, match the underlying generator and library between the operator-enabled and operator-disabled conditions. Evaluate a static library control and a library-growth-only control where feasible. Equalize or explicitly report proposal counts, validation calls, tokens, execution time, and human intervention. Use repeated seeds for stochastic generators and report paired task-level outcomes with uncertainty. Do not count duplicate proposals as distinct successes.

Pre-register the primary outcome and budget policy. A small pilot can establish feasibility and estimate variance; it should not be presented as a confirmatory result.

## 15. Testable hypotheses and failure conditions

| ID | Hypothesis | Evidence against the scoped hypothesis |
|---|---|---|
| DF-H1 | A bounded digital family supports reproducible method-learning closure. | The selected contract and oracle cannot produce reproducible verdicts within the declared budget. |
| DF-H2 | Hierarchical transfer generates useful unstored proposals beyond exact imitation. | No additional validated proposals under matched conditions. |
| DF-H3 | Method-relevant trees improve proposal efficiency relative to unconstrained substitution or generic taxonomies. | No improvement in the predeclared efficiency metric. |
| DF-H4 | Independent SI–LLM fusion improves validated coverage under a fixed budget. | Fusion adds no coverage or consumes more resources without compensating benefit. |
| DF-H5 | Validated transfer operators improve held-out learning beyond library growth alone. | The operator-enabled arm fails to outperform its matched control. |
| DF-H6 | A common kernel can be reused across at least two digital task families through bounded plugin changes. | Kernel redesign or unbounded manual adaptation is required. |

These are scoped tests, not universal falsifications of all possible method-learning systems. A failed experiment must identify whether the residual lies in the representation, organization, generation, implementation, oracle, or operator-learning stage. An inconclusive experiment must not be relabeled as support.

## 16. A resource-conscious engineering roadmap

| Phase | Deliverable | Exit criterion |
|---|---|---|
| 0 | Subject-SOS and tree conformance fixtures | Deterministic relation and admission tests pass |
| 1 | Pure SI transfer kernel | Reproducible bounded candidate generation with provenance |
| 2 | First digital closure lab | Independent verdicts and archived counterexamples |
| 3 | Heterogeneous proposal lab | Budgeted comparison of SI, LLM, evaluator and fusion |
| 4 | Operator-learning pilot | Separate operator construction and held-out evaluation |
| 5 | Second digital domain plugin | Documented kernel reuse and plugin adaptation cost |
| 6 | Controlled embodied extension | Explicit safety, execution and evidence contracts |

The immediate objective is phases 0–2, not simultaneous completion of every phase. Manual tree construction and operator proposals are acceptable at first if disclosed and measured. Automation should target bottlenecks identified through actual episodes rather than anticipated complexity.

## 17. Relation to the broader SI research program

IBMT supplies a candidate proposal-generation pillar for DGML-IFL. MET motivates the learning and reuse of methods rather than only outputs. CEVI motivates explicit equivalence boundaries; UTN motivates naming and localization; MES-SI and multi-plane organizational intelligence motivate separating native records from organizational projections. CCC and MDT offer candidate structures for reusable coordination and differential organization. CDE motivates controlled evolution and reversible structural changes.

These relationships are conceptual interfaces, not claims that the systems have already been integrated or that any one of them establishes the empirical hypothesis. The initial IBMT kernel should remain independently implementable. Integration is justified only when a concrete residual or measured opportunity calls for it.

## 18. Beyond the digital boundary

Once a digital learning loop is demonstrated, an embodied extension can be approached through increasingly realistic environments: simulation, instrumented constrained hardware, and finally more open-ended physical tasks. Each step introduces new residuals involving perception, dynamics, safety, and model mismatch.

Simulation success does not establish physical success. A robotic transfer requires a separate action implementation and safety validation contract. A human-in-the-loop experiment may close some parts of the learning loop while leaving autonomy unresolved. The TaskGraph-to-ActionGraph distinction becomes particularly important at this boundary.

The purpose of digital-first sequencing is to isolate the method-learning mechanism before introducing additional sources of uncertainty, not to deny the scientific importance of those sources.

## 19. Open residuals and collective learning

The principal unresolved questions are whether structural transfer yields meaningful novelty beyond ordinary generic reuse; how much human organization is required; whether operator growth survives distribution shift; whether evidence contracts are sufficiently independent; and whether cross-domain reuse is economically worthwhile.

Related research traditions include analogical reasoning, case-based reasoning, program synthesis, inductive programming, imitation learning, transfer learning, meta-learning, and automated theorem proving. A systematic literature review and direct baseline implementation remain future work. This paper does not assert priority over those traditions.

Collective learning should preserve not only successful methods but also failed transfers, test fixtures, counterexamples, operator versions, and the precise scope of each claim. A small reproducible negative result may be more useful to a future relay than a large unverified architecture.

## 20. Conclusion

The Digital-First Method Learning Hypothesis proposes a tractable entry point into a difficult research problem. Instead of waiting for comprehensive world understanding, it asks whether method-learning mechanisms can first be made observable and improvable in bounded digital environments.

The decisive experiment is not whether a system can solve another task. It is whether validated experience changes the system's ability to discover and validate further methods under comparable resources. If that improvement can be reproduced, the resulting structures may become building blocks for broader method intelligence. If it cannot, the evidence should localize the failure and guide the next research relay.

Digital-first is therefore a disciplined order of investigation: establish closure, demonstrate transfer, test operator growth, and expand the boundary only when evidence warrants expansion.

## Repository navigation

- [IBMT-001 — Grand architecture](IBMT-001-Grand-Architecture-and-Research-Thesis.md)
- [IBMT-008 — Closure and domain boundaries](IBMT-008-Method-Learning-Closure-and-Domain-Boundaries.md)
- [IBMT-010 — Growing method intelligence](IBMT-010-From-Method-Transfer-to-Growing-Method-Intelligence.md)
- [Binary search lab](../examples/EX-002-Binary-Search-Method-Transfer-Lab.md)
- [AI coding lab](../examples/EX-003-AI-Coding-and-Executable-Method-Learning-Lab.md)
- [Formal reasoning lab](../examples/EX-004-Formal-Reasoning-and-Proof-Method-Transfer-Lab.md)
- [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- [Testable hypotheses](../research/TESTABLE-HYPOTHESES.md)
- [Open residuals and relay](../research/OPEN-RESIDUALS-AND-RELAY.md)

*Release note: This document is a research proposal. Examples and experimental protocols are illustrative and unexecuted. Relative links refer to the planned repository structure. No DOI registration or empirical validation is asserted.*
