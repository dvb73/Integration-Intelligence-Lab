# 00 · Vision

**Status:** Draft v0.1 · Phase 0 (Foundations and scoping)
**Owner:** Danny van Beekum
**Last updated:** December 2026

This document states why the project exists, what it is trying to prove, what it deliberately does not try to do, and how we will know whether it worked. Later documents (protocol, schema, metrics) must be consistent with this one. If they are not, either they or this document should change, and the change goes in `docs/decisions/`.

---

## 1. Problem

Integrations are among the longest-lived and least-documented assets in an organisation. They connect systems, carry business rules, and are rarely understood in full by anyone once their authors have moved on.

This creates three recurring problems:

1. **Migration.** Moving integrations to another platform means rediscovering what the old platform did, explicitly and implicitly. Documentation is usually missing, stale, or describes intent rather than behaviour.
2. **Change impact.** "What breaks if we change this?" is hard to answer, because the knowledge is spread across flows, mappings, error handlers, schedules and people's heads.
3. **Platform lock-in of knowledge.** The logic of an integration is stored in the format of one vendor's tooling, so the knowledge cannot easily move with the integration.

AI can now write code and documents quickly, which makes these problems look easier than they are. The hard part is not producing text. It is producing a description that is **complete, correct and verifiable**, so that someone (or something) else can rely on it.

## 2. Vision

A platform-neutral, open, machine-readable description of an integration, the **Common Integration Model (CIM)**, that:

- is built on existing open standards wherever they fit (OpenAPI, AsyncAPI, CloudEvents, Enterprise Integration Patterns),
- adds only what those standards cannot express (flow behaviour, mappings, error handling, non-functional behaviour, tests),
- is complete enough that an AI, or a human, can build a functionally equivalent integration on another platform **without seeing the original implementation**,
- and can be kept in sync with the real integration as it changes.

If this works, the CIM becomes the source of truth for *what an integration does*, while platforms become interchangeable ways of *running* it.

## 3. Hypothesis

> **H1.** If an integration is described in a sufficiently complete CIM, a second AI that only has access to the CIM can build a functionally equivalent integration on a different platform.
>
> **H2.** A change made to either the model or the original integration can be traced through the model and applied to the rebuilt integration with limited, reviewable effort.

Both statements are meant to be **falsifiable**. Section 7 defines what would count as evidence for or against them.

## 4. Goals

- **G1.** Define a CIM that reuses open standards and documents its own additions clearly.
- **G2.** Test H1 with an experiment in which one AI extracts the model from a public MuleSoft project and another AI, with no access to the source, builds an Apache Camel implementation from the model alone.
- **G3.** Test H2 by applying changes in both directions (model to Camel, and MuleSoft to model diff to Camel).
- **G4.** Define "it works" through tests written before generation, run against both the original and the rebuilt integration.
- **G5.** Publish the specification, the schema, the experiment protocol, the logs and the findings openly, including negative results.
- **G6.** Learn where human expertise remains necessary, and describe that boundary precisely.

## 5. Non-goals

- **Not a product or a platform.** This project does not build an integration platform, a runtime, or a commercial tool.
- **Not a universal standard.** The CIM is a research artefact. Becoming a widely adopted standard is not a goal of this phase.
- **Not full coverage.** The CIM will not try to describe every feature of every platform. Anything outside its scope is recorded as an explicit gap.
- **Not production-grade migration.** Results on public sample projects do not by themselves show that large enterprise migrations can be automated.
- **Not a replacement for engineers.** The aim is to find out how much of the work can be made reliable and reviewable, not to remove the need for judgement.
- **Not using confidential material.** No data, code, or documents from any employer or client are used.

## 6. Scope of the first experiment

| Aspect | Decision for this phase |
|---|---|
| Source platform | MuleSoft (public project, license permitting) |
| Target platform | Apache Camel |
| Model standards | OpenAPI, AsyncAPI, CloudEvents, EIP, plus CIM additions |
| Test data | Synthetic only |
| AI roles | AI-1 (Extractor) and AI-2 (Builder), strictly separated |
| Change types | A defined set, chosen in advance (see experiment protocol) |

**Why these choices.** MuleSoft is widely used and its projects are inspectable files. Camel is open source and EIP-native, so the translation is relatively direct. That makes it a favourable first target, which is good for a first proof and weak as proof of platform neutrality. A second target is therefore a candidate extension, not part of this phase.

## 7. How we will judge the outcome

Thresholds below are **proposals** and must be confirmed in `03-evaluation-metrics.md` before any experiment run starts. Setting them after seeing results is not allowed.

**Evidence for H1**
- The generated CIM validates against the schema.
- The Camel build passes a proposed ≥ 90% of the shared conformance tests without access to the source.
- Remaining divergences are classified, and most trace to fixable model gaps rather than to unfixable limits.

**Evidence for H2**
- A forward change (model → Camel) is applied with no regressions on the existing tests.
- A reverse change (MuleSoft → re-extracted CIM → Camel) produces a CIM diff that a human reviewer finds accurate and complete.

**Evidence against**
- Passing requires repeated, substantial human correction of the Camel build.
- Key behaviour (error handling, mappings, idempotency) cannot be expressed in the CIM without leaking platform-specific detail.
- Results are not reproducible across runs or across AI models.

**Inconclusive** is an acceptable and reportable result, provided the report says what would be needed to decide.

## 8. Principles

1. **What, not how.** The model describes behaviour, not platform mechanics.
2. **Honest about uncertainty.** Unknowns and assumptions are recorded explicitly and never guessed.
3. **Traceable.** Every element of the model points back to its source.
4. **Tests define truth.** A behaviour is "preserved" only if a test says so.
5. **Barrier integrity.** The information barrier between AI-1 and AI-2 is enforced technically and logged, not assumed.
6. **Reproducible.** Every run records models, versions, prompts and settings.
7. **Open by default.** Specification, schema, tooling and findings are public.
8. **Negative results are published.**

## 9. Risks and open questions

| Risk or question | Why it matters | Mitigation or next step |
|---|---|---|
| The CIM becomes a thin wrapper around MuleSoft concepts | Defeats platform neutrality | Review each element for platform leakage; include a second source or target later |
| Mappings (e.g. DataWeave) are too complex to describe declaratively | Likely the hardest part | Pair every mapping with input → output examples; record limits as gaps |
| The barrier leaks (AI-2 sees source detail) | Invalidates the experiment | Technical packaging of CIM-only input; log what AI-2 receives |
| Results from sample projects do not generalise | Overstated claims | State limitations plainly; avoid enterprise-scale claims |
| AI output is non-deterministic | Single success proves little | Repeat runs; report variance |
| Prior art already covers much of this | Duplication of effort | Survey existing work in Phase 0 and position this project against it |
| License of the chosen public project restricts use | Legal risk | Check and document in each project's `SOURCE.md` |
| Behaviour hidden in runtime configuration or the environment | Not visible in project files | Record as unknowns; note the limits of file-based extraction |

**Open questions for Phase 0**
- Which public MuleSoft project(s) meet the selection criteria?
- What does existing tooling and research already cover, and where does this project differ?
- Which changes make a fair and informative change experiment?
- Which AI models will be used, and how will version drift be handled?
- What license will apply to code, specification and documentation?

## 10. Audience

- Integration architects and engineers facing migrations or hard-to-change integrations
- Teams evaluating AI-assisted migration approaches
- People working on API and integration standards
- Researchers and practitioners interested in verifiable AI-assisted engineering

## 11. Context and transparency

The author is an independent integration architect. The project is driven by professional curiosity and may inform services the author offers in future. The research itself is intended to stand independently: the specification and findings are published openly, methods are documented so others can reproduce or challenge them, and results are reported regardless of whether they are favourable.

## 12. Phase 0 exit criteria

Phase 0 is complete when:

- [ ] This document is reviewed and accepted (or revised) by the author
- [ ] `02-experiment-protocol.md` defines the information barrier and logging rules
- [ ] `03-evaluation-metrics.md` fixes metrics and thresholds *before* any run
- [ ] `04-source-selection.md` records the criteria and the selected public project(s)
- [ ] A short prior-art survey is written and linked from this document
- [ ] The license is decided

## 13. Change log

| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-12 | First draft |
