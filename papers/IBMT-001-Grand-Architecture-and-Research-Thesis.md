# IBMT-001 — Grand Architecture and Research Thesis

## Imitation-Based Method Transfer
### From Bio-Inspired Imitation to Hierarchical Method Transfer and Growing Method Intelligence

| Metadata | Value |
|---|---|
| Research program | IBMT — Research Project No. 100 |
| Authors | Sizhe Tan & GPT-Obot |
| Version | v0.1.0 |
| Research initiation | 2026-11-26 |
| Status | Specification-first research proposal; empirical validation pending |
| License | Apache-2.0 |

## Abstract

Imitation-Based Method Transfer (IBMT) proposes a bottom-up computational approach to method learning. Inspired by animal imitation and behavioral adaptation, it treats imitation as a restricted form of method transfer and explores controlled relaxation of equivalence constraints as a mechanism for generating new method proposals. Methods are represented through a Subject–State–Operation–State (Subject-SOS) structure. Existing method knowledge is organized into clusters and hierarchical differential trees, enabling a minimal transfer kernel that preserves the operation while varying the subject, initial state, and resulting state under explicit structural constraints.

The framework separates proposal generation from execution, validation, and knowledge promotion. It further introduces a heterogeneous SI–LLM architecture in which Structural Intelligence (SI) and large language models (LLMs) can independently generate proposals, expose complementary residuals, and support on-demand contextual perspectives without requiring exhaustive persistent knowledge organization. Validated transfer experiences may eventually support the emergence of reusable transfer operators, including CCC and MDT structures.

IBMT advances the Digital-First Method Learning Hypothesis: initial breakthroughs in method learning may occur within controllable, executable, and verifiable digital environments without requiring comprehensive understanding of the physical world. The immediate objective is a small, falsifiable computational kernel; the long-term objective is to investigate whether the capacity to learn methods can itself grow.

**Keywords:** method learning, imitation, hierarchical transfer, Subject-SOS, differential trees, Structural Intelligence, LLM, digital biomimetics, residual localization, digital-first learning.

## 1. Research declaration

> Intelligence does not necessarily need to begin with advanced method generation. It may begin with imitation, proceed through controlled relaxation of equivalence constraints, accumulate validated transfer experiences, and gradually transform these experiences into reusable operators for further method learning.
>
> Method learning need not wait for a complete understanding of the physical world. Its initial breakthroughs may emerge within controllable, executable, and verifiable digital environments.
>
> The long-term objective is not merely to accumulate more methods, but to develop structural mechanisms through which the ability to discover, generate, validate, and transfer methods can itself grow.

IBMT is the 100th project in the authors' research sequence. Its significance lies not in its ordinal number alone, but in the convergence of earlier structural research toward a concrete method-learning mechanism. The project number is an internal research designation, not a claim that a DOI has already been registered.

## 2. Motivation: from structural intelligence to method intelligence

A system may possess substantial knowledge without possessing an explicit mechanism for discovering which known methods can be reused under changed circumstances. Method learning concerns this transition from stored competence to newly applicable competence.

Parameter learning can encode methods implicitly. Explicit method learning instead seeks inspectable records of methods, applicability conditions, transfer paths, validation evidence, and reusable operators. These approaches are complementary rather than mutually exclusive. An LLM may exhibit useful method knowledge that is not available as an explicit method record; an SI system may preserve and reuse validated structural knowledge without repeatedly reconstructing it through language-model inference.

IBMT asks a deliberately restricted question: can a system generate useful, previously unstored method proposals by controlled variation of known methods, using a small explicit structural kernel?

The question is narrower than general intelligence, autonomous scientific discovery, or unrestricted program synthesis. That restriction is a research advantage: it permits independent implementation, controlled experiments, and localized falsification.

## 3. Digital biomimetics: imitation as a starting point

Animal behavior offers examples of imitation, adaptation, exploration, and reuse of acquired skills. A cat that observes another cat jumping onto a platform may provide an intuitive illustration of the distinction between repeating a behavior and adapting it to a changed subject or environment.

IBMT abstracts this distinction into a computational hypothesis. It does not claim that animal brains implement Subject-SOS records, differential trees, or the proposed algorithm. Biological observation is an inspiration source, not evidence of neural implementation.

Three research levels are distinguished:

| Level | Mechanism | Scope |
|---|---|---|
| L1 | Imitation | Reuse under strong equivalence constraints |
| L2 | Hierarchical method transfer | Controlled relaxation of subject and state constraints; fixed operation |
| L3 | Advanced hybrid transfer | Operation adaptation, composition, cross-cluster transfer, learned operators |

L1 is a special case of L2 under identity or explicitly authorized strong equivalence. L3 is a research direction, not a requirement for the initial kernel. Relaxing constraints increases the candidate space, but does not necessarily increase useful intelligence: additional candidates can be invalid, redundant, or expensive to validate.

## 4. Grand architecture

![IBMT grand architecture](../figures/Fig-001-IBMT-Grand-Architecture.png)

*Figure 1. Planned architecture: bio-inspired abstraction, fixed-operation kernel, heterogeneous proposal generation, validation, and structural growth.*

```mermaid
flowchart TD
    A[Bio-inspired imitation] --> B[Subject-SOS method knowledge]
    B --> C[Clusters and differential trees]
    Q[Transfer task] --> D[SI transfer kernel]
    C --> D
    Q --> E[Independent LLM proposal provider]
    D --> F[Candidate fusion and residuals]
    E --> F
    F --> G[Domain execution and validation]
    G --> H[Evidence and falsification]
    H --> I[Validated method archive]
    H --> J[Structural revision proposals]
    I --> C
    J --> K[Governed transfer-operator learning]
    K --> C
```

The architecture contains four separable responsibilities: native method representation, proposal generation, domain-specific execution and validation, and governed knowledge evolution. The pure SI kernel must remain independently executable. LLM integration and structural growth are extensions whose contributions must be measured separately.

## 5. Subject-SOS: the native method representation

A method record is represented as

$$M=(S,A,O,B), \qquad S:A\xrightarrow{O}B.$$

Here $S$ is the subject or executing system, $A$ the initial state, $O$ the operation, and $B$ the resulting or intended state. A record should additionally carry identity, provenance, applicability conditions, evidence, and version information. These annotations do not replace the four-field core.

| Record | Subject | Initial state | Operation | Result state |
|---|---|---|---|---|
| Capability knowledge | Cat | Unspecified | Jump | Unspecified |
| Behavioral method | Cat A | Floor | Jump | Chair |
| Computational method | Search routine | Sorted integer sequence | Binary search | Target index or absence |

Operation is mandatory. As a proposed minimum convention, at least one of the other three fields must carry a meaningful constraint. This supports partial capability knowledge without treating it as a complete executable method. Unknown, unspecified, and explicitly unconstrained values must remain distinguishable; none is automatically a wildcard for successful transfer.

The granularity of an operation must be explicit. A high-level operation such as `grasp` is not identical to a particular actuator trajectory. Likewise, an abstract binary-search procedure is not necessarily identical to every concrete implementation. The MVP freezes operation identity at a declared abstraction level.

## 6. Method clusters and hierarchical differential trees

Existing methods may be grouped by shared ancestry, transfer history, or an explicitly declared common method template. A cluster is an organizational aid rather than proof that every member is mutually transferable.

For each field, the initial design permits a corresponding hierarchical differential tree:

- $T_S$: subject organization;
- $T_A$: initial-state organization;
- $T_O$: operation organization;
- $T_B$: result-state organization.

The operation tree is available for indexing and future extensions, but operation variation is disabled in the core MVP. Native method records remain intact; organizational trees reference those records or their field concepts rather than duplicating the underlying method knowledge.

A hierarchy is meaningful only relative to its perspective and version. Biological taxonomy, data type, physical capability, and functional compatibility are different perspectives. A shared ancestor in one hierarchy does not establish applicability under another.

The initial implementation should use a small number of manually constructed, versioned trees. Automatic tree discovery, unrestricted multi-perspective expansion, and distributed Mountain-Echo Search are deferred. Ordinary indexed tree queries are sufficient to test the basic hypothesis.

## 7. Hierarchical method transfer: the core MVP

Let a source method and target candidate be

$$M_1=(S_1,A_1,O,B_1), \qquad M_2=(S_2,A_2,O,B_2).$$

For a declared tree $T$, define the directional structural relation

$$R_T(x,y)=\operatorname{Same}(x,y)\lor\operatorname{Sibling}_T(x,y)\lor\operatorname{Descendant}_T(y,x).$$

The descendant clause means that the target is a descendant of the source, not the reverse. Sibling means distinct nodes with a shared immediate parent. Same denotes canonical identity in the MVP; additional semantic equivalence requires an explicit contract. Missing or unresolved nodes do not pass by default.

A candidate qualifies for structural admission when

$$\operatorname{Admit}_{SI}(M_1,M_2)=\operatorname{SameOp}(O_1,O_2)\land R_{T_S}(S_1,S_2)\land R_{T_A}(A_1,A_2)\land R_{T_B}(B_1,B_2).$$

The source and candidate must also satisfy the schema, task constraints, and applicable cluster policy. The all-identical case represents imitation or exact reuse; at least one changed field is required to count a candidate as a nontrivial transfer.

```python
# Illustrative pseudocode; not a tested implementation.
def propose(source, task, indexes, budget):
    if not complete_for_transfer(source):
        return []
    proposals = []
    for target in bounded_candidates(source, task, indexes, budget):
        if not schema_valid(target) or not task_compatible(target, task):
            continue
        if target.operation_id != source.operation_id:
            continue
        relations = [
            relation(indexes.subject, source.subject, target.subject),
            relation(indexes.initial, source.initial, target.initial),
            relation(indexes.result, source.result, target.result),
        ]
        if all(r in {"SAME", "SIBLING", "DESCENDANT"} for r in relations):
            proposals.append(formal_proposal(source, target, relations))
    return proposals
```

Candidate generation may use indexed retrieval and bounded combinations of eligible field values. It must not silently enumerate an unlimited Cartesian product. A target result is an intended postcondition until verified, not an observed outcome.

### 7.1 Structural admission is not method validity

The conjunction establishes a formal proposal under the declared SI rule. It does not establish that the operation will succeed. Even when each field relation passes independently, their combination may fail because of interactions among subject capability, environment, operation preconditions, and target requirements.

For example, a cat may be structurally eligible for a jump transfer while a wet surface or an excessive target height prevents safe execution. This is a cross-dimensional compatibility residual. The example is illustrative and does not call for animal experimentation.

The distinction between a formal proposal and a validated method is fundamental to IBMT.

## 8. Heterogeneous SI–LLM method transfer

Persistent hierarchies cannot economically encode every practically relevant perspective. Attempting to do so risks perspective explosion: a proliferation of overlapping trees whose construction and maintenance costs exceed their reuse value.

IBMT therefore proposes two distinct LLM roles:

1. Contextual evaluator: examine SI candidates for missing preconditions, interacting factors, and counterexamples.
2. Independent proposal provider: generate candidates under the same task and fixed-operation constraints without first seeing the SI candidate set.

The second role preserves the possibility of discovering candidates outside the explicit hierarchy. LLM proposals must satisfy shared schema and operation contracts, but need not pass the SI-specific hierarchy rule to enter the hybrid evaluation queue. Their provenance and admission route must be recorded separately.

Let $C_{SI}$ and $C_{LLM}$ denote normalized candidate sets. Their intersection identifies common proposals; their directional differences identify potentially complementary discoveries or errors. Candidate identity must be established through canonical fields and declared semantic normalization, not superficial textual similarity.

| Region | Research interpretation |
|---|---|
| $C_{SI}\cap C_{LLM}$ | Agreement worth examining; not independent proof |
| $C_{SI}\setminus C_{LLM}$ | Explicit structural discoveries, possible LLM omissions, or SI errors |
| $C_{LLM}\setminus C_{SI}$ | Possible implicit knowledge spillover, structural gaps, or LLM errors |

The providers are architecturally independent during generation, not necessarily statistically independent. Shared knowledge and common misconceptions may produce correlated errors. Agreement must never substitute for external validation.

A candidate fusion record should preserve source method, target Subject-SOS, provider identity, structural evidence, contextual rationale, unresolved residuals, and validation status. Numerical confidence scoring is deferred to an extension.

## 9. Perspective lifecycle and growing transfer intelligence

IBMT distinguishes persistent perspectives, task-local on-demand perspectives, and emerging perspectives that may deserve persistence after repeated validation.

An LLM may identify a relevant factor absent from the current trees. That factor initially remains a hypothesis or residual. Repeated occurrence, successful predictive discrimination, and demonstrated reuse value may justify promoting it to an explicit organizational structure.

The proposed lifecycle is:

```text
Task-local contextual insight
  -> recorded residual
  -> independent validation
  -> recurring structural pattern
  -> proposed perspective or transfer operator
  -> held-out evaluation and governance
  -> persistent, versioned structure
```

A transfer experience is more than a newly learned method. It can also record the source-target relation, the conditions that made transfer possible, failed alternatives, and the evidence supporting its applicability boundary.

Collections of such experiences may support CCC and MDT structures from the broader SI research program. In IBMT these are prospective representations of reusable relational and transfer knowledge, not automatically generated artifacts of the first kernel. Their precise interfaces and growth mechanisms require separate specifications and experiments.

A candidate transfer operator can be represented provisionally as a guarded transformation $\tau$ with an applicability predicate, a field transformation, provenance, and supporting evidence. Its value must be assessed on new tasks, not merely on the experiences from which it was derived.

The central long-term hypothesis is that method knowledge and method-generation capability may grow together. Accumulating records alone does not demonstrate such growth; improved performance under controlled budgets and held-out tasks is required.

## 10. Method learning closure and domain boundaries

IBMT separates three kinds of intelligence: method proposal generation, method implementation, and method validation. A proposal generator need not itself control every executing subject.

The closure is:

```text
Task -> Proposal -> Implementation -> Execution -> Evidence
     -> Validation / Falsification -> Archive / Revision -> Future Task
```

A minimal lifecycle distinguishes raw candidates, admitted proposals, tested proposals, validated methods, falsified proposals, and inconclusive outcomes. A failed execution may falsify a particular implementation or applicability claim without falsifying the abstract operation universally. Evidence scope must be preserved.

| Domain | Implementation and validation interface | Initial research role |
|---|---|---|
| Digital computation | Executable functions, reference algorithms, test oracles | Core MVP |
| Programming | Sandboxed code generation and independent tests | Core closure |
| Formal reasoning | Proof construction and proof checking | Controlled extension |
| Robotics | Action planning, control, sensors, simulation | Embodied extension |
| Daily life | Human execution and feedback | Human-in-the-loop exploration |
| Animal behavior | Observation and existing behavioral evidence | Biomimetic inspiration |

A domain plugin may supply semantic typing, operation binding, precondition checks, execution, and evidence collection. A universal transfer kernel is a proposed architectural separation, not a demonstrated universal algorithm. Expressibility, transferability, executability, verifiability, and relayability determine a task's closure readiness.

## 11. The Digital-First Method Learning Hypothesis

**Research hypothesis:** Method learning may achieve initial local breakthroughs in controllable, executable, and verifiable digital environments without requiring comprehensive understanding of the physical world.

Digital environments offer inexpensive repetition, explicit state, executable operations, test oracles, controlled variation, and often reversible experimentation. AI Coding can connect abstract proposals to implementations, while independent tests and formal checks can provide evidence that is not merely another language-model opinion.

This suggests a research sequence:

1. Discover useful abstractions from biological and human intelligence.
2. Implement minimal transfer mechanisms in digital computation.
3. Establish execution, validation, and falsification closure.
4. Accumulate validated methods and test reusable transfer operators.
5. Investigate expansion into formal reasoning, robotics, and other domains.

Digital-first does not imply digital-only. Nor does it imply that parameter learning must be abandoned, that digital tasks are universally easy to verify, or that success in a digital environment establishes transfer to the physical world. The latter requires independent evidence.

For a resource-constrained research program, the hypothesis offers a practical route: study a mechanism that may contribute to more general intelligence without first attempting to build general intelligence itself.

## 12. Worked example: binary-search transfer

Consider a known binary-search method over an ascending integer sequence. Its intended result is an index of a matching target, or an explicit absence result.

A candidate changes the initial state to an ascending timestamp sequence while preserving the abstract operation and result contract. If the subject supports the relevant comparison interface, the state hierarchy admits the change, and the result semantics remain compatible, the SI kernel can generate a formal transfer proposal.

The implementation must then bind a consistent comparator and verify the ordering precondition. A reference linear search can serve as a test oracle, checking membership and valid index semantics rather than requiring the same duplicate index when multiple matches are allowed.

| Test case | Expected interpretation |
|---|---|
| Ordered timestamps with present target | Candidate should return a valid matching index |
| Empty sequence | Explicit absence result |
| Duplicate targets | Any matching index, if permitted by the contract |
| Unsorted sequence | Reject precondition or expose invalid applicability |
| Inconsistent comparator or unordered NaN values | Reject or require a defined total-order policy |

These are proposed tests, not measured results. A useful learning outcome would be evidence that ordering and comparator consistency are more informative transfer perspectives than conventional data-type ancestry alone. The experiment must distinguish ordinary generic-program reuse from genuinely new method proposals; both are useful baselines, but only the latter supports a stronger method-learning claim.

## 13. Integration with the broader SI research program

IBMT is intended as a small proposal-generation mechanism within a larger research lineage, not a replacement for that lineage.

| Prior direction | Proposed contribution to IBMT |
|---|---|
| UTN | Canonical naming, typing, granularity, and localization |
| CEVI | Contextual equivalence and validation boundaries |
| MET | Method learning and cross-domain method transfer |
| DGML-IFL | Proposal, execution, evidence, falsification, and iteration |
| Method Learning RP-001 | Multi-center Brain Unit closure |
| Method Learning RP-002 | Grammar-constrained generation and control |
| Method Learning RP-003 | Question servo and TaskGraph-to-ActionGraph planning |
| MES-SI | Horizontal discovery and group retrieval |
| Multi-Plane Organizational Intelligence | Separation of native knowledge and organizational planes |
| SBDI | Framework–plugin boundary and co-evolution |
| CDE | Governed structural changes and reversible deltas |
| ISGFTR | Intelligence spillover, transfer, and relay |

In the six-Brain-Unit DGML-IFL architecture, IBMT primarily contributes to proposal generation. Knowledge retrieval and question slicing precede it; implementation, validation, and iterative falsification follow it. The kernel can nevertheless be implemented and tested without the full architecture.

The lineage is conceptual. Formal interoperability and bibliographic links to released versions must be checked before publication; this paper does not invent DOI identifiers or assert completed integration.

## 14. MVP scope and staged implementation

| Phase | Deliverable | Exit condition |
|---|---|---|
| 0 | Schema and conformance fixtures | Deterministic field and relation tests pass |
| 1 | Pure SI fixed-operation kernel | Reproducible candidate admission and rejection |
| 2 | Digital execution closure | Evidence-backed promotion and falsification on a bounded task family |
| 3 | SI–LLM hybrid comparison | Controlled comparison of provider contributions |
| 4 | Transfer-operator learning | Held-out evidence of reusable operator value |
| 5 | Advanced and cross-domain transfer | Independent domain-specific validation |

The first implementation should use a small method archive, manually curated trees, bounded candidate generation, and a digital test harness. Operation substitution, unrestricted composition, automated perspective discovery, complex scoring, and autonomous CCC/MDT growth are not prerequisites.

Specification conformance precedes runtime evaluation. Structural updates should be versioned, evidence-linked, reversible where practical, and separated from the evaluation dataset to prevent leakage.

## 15. Validation and comparative research

The evaluation should include exact reuse, unconstrained substitution, pure SI hierarchical transfer, independent LLM generation, SI with LLM contextual evaluation, and heterogeneous dual-plane fusion. Existing generic algorithms and case-based retrieval should be included where relevant.

Comparisons must use equivalent tasks, candidate budgets, and validation resources. Record model versions, prompts, hierarchy versions, random seeds where applicable, and external knowledge access. Because LLMs may already know benchmark solutions, distinguish previously known method retrieval from novel transfer within the experimental archive; do not claim global novelty from archive novelty.

Suggested measures include:

- Validated candidate yield and invalid-candidate ratio;
- Coverage of known valid targets in bounded benchmark sets;
- Unique validated candidates contributed by each provider;
- Generation, maintenance, and validation costs;
- Residual discovery and localization accuracy;
- Held-out performance before and after structural or operator learning.

For open-ended tasks without an exhaustive ground-truth set, report observed validated yield rather than claiming complete recall. Inconclusive cases should remain visible. The hybrid approach may increase coverage while also increasing validation cost; superiority is an empirical question.

## 16. Research claims and falsifiability

| ID | Proposition | Status / potential falsifier |
|---|---|---|
| H-001 | Exact imitation is a restricted transfer case | Model definition; test conformance, not biological universality |
| H-002 | Hierarchical transfer generates useful unstored candidates | No valid new candidates on held-out tasks |
| H-003 | Method-relevant hierarchies improve filtering | No advantage over general hierarchies under equal budgets |
| H-004 | SI and LLM contribute complementary valid candidates | No reproducible unique validated contributions |
| H-005 | Dual-plane fusion improves coverage under some budgets | No gain relative to the strongest matched baseline |
| H-006 | On-demand perspectives reduce persistent organization burden | Maintenance savings outweighed by inference and validation costs |
| H-007 | Transfer experiences support reusable operators | Learned operators fail on held-out tasks |
| H-008 | Digital environments support a complete learning closure | Failure to produce evidence-backed method promotion |
| H-009 | Operator accumulation improves subsequent learning | No sustained gain or increased error under controlled evaluation |
| H-010 | Domain plugins extend the kernel's applicability | Required domain changes invalidate the proposed common kernel |

The hypotheses are proposed research commitments, not empirical findings. Detailed protocols belong in the research registry and validation roadmap.

## 17. Related research and differentiation

IBMT intersects established research in analogical reasoning, case-based reasoning, imitation learning, transfer learning, program synthesis, inductive programming, and meta-learning. Structural correspondence, retrieval and adaptation, reusable abstractions, and learning-to-learn are not new ideas in isolation.

The proposed research contribution is the particular combination of a restricted Subject-SOS transfer kernel, explicit directional hierarchical admission, independently testable SI–LLM proposal routes, evidence-governed structural growth, and a digital-first learning strategy.

A systematic literature review is pending. No priority, novelty relative to all prior work, or performance superiority is asserted. The related-work document should establish concrete baselines and verified bibliographic references before formal release.

## 18. Open residuals and research boundaries

The principal unresolved issues include the semantic adequacy of Subject-SOS for complex methods; operation granularity; directional equivalence; multi-field interactions; candidate explosion; hierarchy maintenance; LLM hallucination and correlated errors; independent validation; and the distinction between reusable operator learning and memorization.

Further questions concern whether useful perspectives can be promoted without overfitting, whether structural growth remains economical, and whether transfer across domains preserves enough of the kernel to justify a common architecture.

Safety and governance remain domain-dependent. Generated code should execute in bounded environments; physical and human actions require appropriate authorization and safety checks. Failed or unverified proposals must not be promoted as established methods.

## 19. Repository reading map

| Companion document | Responsibility |
|---|---|
| [IBMT-002](IBMT-002-From-Imitation-to-Method-Transfer.md) | Imitation and constraint relaxation |
| [IBMT-003](IBMT-003-Subject-SOS-Method-Representation.md) | Native method representation |
| [IBMT-004](IBMT-004-Method-Clusters-and-Hierarchical-Differential-Trees.md) | Clusters and organization |
| [IBMT-005](IBMT-005-Hierarchical-Method-Transfer-MVP-Algorithm.md) | Core algorithm |
| [IBMT-006](IBMT-006-Heterogeneous-SI-LLM-Dual-Plane-Method-Transfer.md) | Hybrid proposal architecture |
| [IBMT-007](IBMT-007-Growing-Transfer-Intelligence-CCC-and-MDT.md) | Transfer intelligence growth |
| [IBMT-008](IBMT-008-Method-Learning-Closure-and-Domain-Boundaries.md) | Closure and domain interfaces |
| [IBMT-009](IBMT-009-Digital-First-Method-Learning-Hypothesis.md) | Strategic hypothesis |
| [IBMT-010](IBMT-010-From-Method-Transfer-to-Growing-Method-Intelligence.md) | Synthesis and relay |

Implementation contracts are planned in `../specs/`; experimental designs in `../examples/`; extensions in `../extensions/`; and claim tracking and validation protocols in `../research/`. Links and figures in this initial paper refer to the agreed repository plan and may not yet exist during staged authoring.

## 20. Conclusion and relay invitation

IBMT proposes a deliberately small entrance into a large research problem. It begins with imitation, preserves operation identity, relaxes selected structural constraints, and generates explicit method proposals. It then separates the validity of the proposal-generation rule from the practical validity of the resulting method.

The heterogeneous SI–LLM extension seeks to exploit complementary knowledge mechanisms without forcing exhaustive structural organization. The growing-intelligence extension asks whether validated transfer experiences can become reusable operators for further method learning. The digital-first hypothesis identifies a practical environment in which these questions can be tested independently of comprehensive world understanding.

The project invites researchers to implement the minimal kernel, challenge its assumptions, contribute counterexamples, compare it with established alternatives, and relay validated improvements. Partial successes and well-localized failures are both legitimate research contributions.

**The objective is not simply to learn more methods, but to investigate how the ability to learn methods can itself grow.**

---

*IBMT — Research Project No. 100. Specification-first, digital-first, MVP-driven, and open to collective learning.*
