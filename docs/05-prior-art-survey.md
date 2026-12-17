# 05 · Prior-art survey

**Status:** Draft v0.1 · Phase 0 (Foundations and scoping)
**Survey date:** 17 December 2026
**Linked from:** `00-vision.md` (Phase 0 exit criteria)

The purpose of this survey is to find out what already exists, so that this project claims only what is actually new, reuses what is already good, and measures itself against real alternatives.

## 1. Method and limits

This survey is based on web searches and a reading of the most relevant pages on the survey date. It is **not exhaustive**.

- Vendor pages describe vendor products. Performance claims (speed-ups, savings) are vendor statements and are **not verified** here.
- "I did not find X" means exactly that. It does not prove X does not exist.
- Patents are noted where they surfaced. Their claims were **not analysed**. This is not legal advice; see section 7.
- Papers were read at abstract or excerpt level, not in full.
- Tools evolve quickly. Camel Kit, for example, is marked pre-release in its own documentation.

Areas not covered: TIBCO, SAP and Oracle migration tooling, MuleSoft's own Mule 3 → 4 tooling, commercial migration consultancies beyond those named below.

## 2. Summary of findings

1. **The two-step pattern (AI reads the source, produces a reviewable document, then another AI builds the target) is already established and commercial.** It is not new and must not be presented as new.
2. **A direct competitor to the Mule → Camel experiment exists as open source:** Camel Kit, an Apache Camel project.
3. **Workato and TCS already offer the "documentation → AIRO builds recipes" pattern for MuleSoft migrations.**
4. **Several other vendors offer Mule → X converters** (Boomi, WSO2/Ballerina, and others), all as pairwise source → target tools.
5. **Using EIP as a platform-independent integration model is old and well studied**, including model-driven engineering work and BPMN-based integration-flow models.
6. **Arazzo 1.1 (OpenAPI Initiative) now covers sequences of API calls across OpenAPI and AsyncAPI.** It overlaps with part of the planned CIM flow layer and should be evaluated for reuse.
7. **I did not find** an open, schema-validated, platform-neutral model combined with an enforced information barrier between extraction and generation, shared conformance tests, and change experiments in both directions. That is where this project can differ. It is a finding about my search, not a guarantee.

## 3. Closest existing work: AI-assisted migration tools

### 3.1 Camel Kit (Apache Camel)

**What it is.** A set of workflows and skills that add structure to Camel development in AI coding assistants. It includes a migration workflow for MuleSoft Mule 3.x/4.x, Microsoft BizTalk, legacy Camel and JBoss Fuse projects to Camel 4 with YAML DSL routes.

**How it works (per its documentation).**
- Detects the source platform from XML namespaces and build files.
- Builds a property graph of the codebase from nine parsers (flows, connectors, endpoints, transforms, error handlers).
- Produces a **design package** before generating code, including a migration analysis that records each behavioural assumption and evidence gap with a stable ID and a status of Confirmed, Inferred or Unknown.
- Produces one technical design document per Mule flow.
- Maps Mule components to Camel components using a shipped mapping guide, and verifies targets against the Camel catalog.
- Treats DataWeave as a semantic mapping to be extracted and confirmed, not translated line by line.
- Generates Citrus tests as a later stage.
- Has an approval gate between stages.
- A direct code-generation mode is described as development snapshot only; the released version produces the design package.

**Relevance.**
- It validates the project's central intuition: understand and document first, build second, record unknowns explicitly.
- Its Confirmed / Inferred / Unknown status closely resembles the CIM `assumptions` / `unknowns` idea.
- It is a **source → Camel** tool. Its intermediate artefacts are prose design documents, not a formal platform-neutral schema, and nothing I read describes an enforced barrier or a shared source/target test harness.

**Implication.** Camel Kit should be treated as the **baseline** for the experiment (see section 8).

### 3.2 Workato AIRO with TCS CodePlus

**What it is.** Workato describes AIRO as an AI automation engineer that builds recipes, agents, APIs and MCP servers, and that is reachable from MCP-compatible clients such as Claude Code and Cursor.

**The migration pattern (from a Workato blog dated 3 December 2026).**
- A discovery tool (TCS CodePlus, not a Workato product) reverse-engineers the legacy estate into a business requirements document: source inventory, mappings, connections, schemas, DataWeave interpretation.
- AIRO reads that document plus user instructions, asks clarifying questions, shows a blueprint, then builds the recipe.
- Humans can review and correct the document before anything is built.
- Workato says feeding raw legacy artefacts directly to AIRO works but is not optimal, because it can carry technical debt over.
- The same post lists four questions to ask any AI-assisted migration offer, including what reviewable intermediate document exists and how tests are produced and run. It says test cases were described in the session, not shown.

Workato also markets a migration program and an accelerator called Workbench with vendor-stated speed-ups. These claims are unverified.

**Relevance.**
- This is essentially the pattern in the original Workato idea, already productised by Workato and a large integrator.
- Its intermediate document is a requirements document, not an open formal schema.
- It is built for one target (Workato) and is vendor-led.

### 3.3 Boomi-related migration offerings

- **Boomi Bridge** (Boomi marketplace listing): an AI-powered utility that converts legacy integration components into Boomi components, using a Claude model via AWS Bedrock.
- **LevelShift** (Boomi marketplace and own site): an agentic Mule → Boomi accelerator with automated validation that compares migrated and source integrations, plus a DataWeave → Groovy converter agent. Speed and effort claims are vendor statements.

### 3.4 WSO2 Integrator

A migration tool (`bal migrate-mule`) converts Mule flows to Ballerina code, covering listeners, requests, DataWeave, routers and error handling. It converts Mule tests where they exist and offers an optional AI-enhancement step.

### 3.5 Gravitee (API gateway migration)

An agent skill made of Markdown instructions: one source-agnostic method file plus one reference file per source gateway. It is aimed at API gateway configuration rather than integration flow logic, but the **"one method, per-source reference files"** structure is a useful design idea. It also stresses that failures can be silent by default and must be checked explicitly.

### 3.6 Reverse direction: leaving Workato

A competitor's blog describes exporting Workato recipes via Recipe Lifecycle Management and using an AI coding agent to rebuild them on another platform. This shows the same pattern working in the opposite direction, and that export formats are already a practical source for extraction.

### 3.7 Observation across all of these

Every tool above is **pairwise**: one source platform to one target platform. With N sources and M targets that needs N × M converters. A neutral model needs N extractors and M generators. That is the structural argument for the CIM, and it is an argument that must be **demonstrated**, not assumed.

## 4. Open standards relevant to the CIM

| Standard | Relevance | Overlap with planned CIM | Action |
|---|---|---|---|
| **OpenAPI** | Synchronous API contracts | Reuse directly | Reference by `$ref` |
| **AsyncAPI** | Event and message contracts | Reuse directly | Reference by `$ref` |
| **CloudEvents** | Event envelope | Reuse directly | Use as envelope |
| **Arazzo 1.1** (OpenAPI Initiative) | Describes sequences of API calls and the dependencies between them, with criteria for success or failure; version 1.1 adds AsyncAPI sources | **Significant**, for the flow layer of API-call orchestration | Evaluate as the flow layer; record the decision in an ADR |
| **Enterprise Integration Patterns** | Vocabulary for routing and transformation | Reuse as vocabulary | Controlled list of pattern names |
| BPMN-based integration-flow modelling | Academic and industrial work expressing EIP flows in BPMN, independent of runtime | Conceptual overlap | Review as prior art |

**Key point on Arazzo.** It aims to be a deterministic, human- and machine-readable description of API workflows and is positioned partly as a source for generating integration code. If it can express the flow layer, the CIM should **extend or profile it** instead of inventing a parallel flow language. What Arazzo does not appear to cover, from what I read, is the integration-specific behaviour the CIM adds: mapping rules with examples, routing patterns, idempotency and ordering, batching, schedules, traceability and embedded conformance tests. This needs to be checked against the full specification before the decision is final.

## 5. Research and industrial experience

| Source | What it shows | Relevance |
|---|---|---|
| Google, LLM-based code migrations (arXiv 2501.06972) | An experience report on LLM-assisted migrations across several teams, stressing validation and safe rollout; explicitly not a controlled study | Supports tests-first and staged rollout; shows value of careful measurement |
| Bloomberg, hybrid LLM-deterministic pipelines (arXiv 2611.05457) | Industrial experience applying LLM migration pipelines across thousands of repositories, distilled into patterns | Supports mixing deterministic tooling (parsers, validators) with LLMs |
| LegacyTranslate (arXiv 2603.14054) | PL/SQL → Java translation at a financial institution; without grounding in target APIs, almost nothing compiled; the full pipeline reached about 53% compilation and 34% test-pass rates | Different domain and much larger scale, but a warning that pass rates can be low and that **grounding in the target platform's API/catalog matters** |
| Requirements generation for legacy applications (arXiv 2506.10984) | A two-stage approach: generate requirements from legacy code, then generate modernised code | Same spirit as the two-AI design |
| Pesl, LLMs for automated system integration (arXiv 2504.08490) | LLMs for service discovery and composition; results helpful but not always fully correct | Adjacent; supports "close approximation, human completes" as a realistic outcome |
| Guaraná, model-driven EAI (Frantz et al., 2021) | A domain-specific modelling language and cloud platform for enterprise application integration based on integration patterns | Prior art for EIP-based neutral modelling, before LLMs |
| BPMN-based integration-flow modelling (Springer; related patents) | EIP control and data flow expressed in BPMN as a runtime-independent semantic model, including exception-handling patterns | Prior art for platform-independent flow and error-handling models |

## 6. Where this project differs

Differences are listed as **hypotheses to demonstrate**, not as established advantages.

| Dimension | Camel Kit | Workato + CodePlus | Boomi / WSO2 converters | This project (planned) |
|---|---|---|---|---|
| Direction | Source → Camel | Source → Workato | Source → one target | Source → neutral model → any target |
| Intermediate artefact | Design package (prose + evidence statuses) | Business requirements document | Mostly direct conversion | Formal, schema-validated CIM |
| Open and vendor-neutral | Open source; Camel-specific | Vendor-led | Vendor/partner-led | Open spec and schema; no target preference |
| Unknowns recorded | Yes (Confirmed / Inferred / Unknown) | Review step; not detailed in the source I read | Not seen | Yes (`assumptions`, `unknowns`) |
| Sufficiency of the artefact tested by a barrier | Not seen | Not seen | Not seen | **Yes, by design** (AI-2 sees only the CIM) |
| Shared source/target tests defined first | Tests generated as a later stage | Described, not shown | Some validation claimed | **Yes, written before generation** |
| Reverse change (source change → model diff → target) | Not seen | Not seen | Not seen | **Yes** |
| Negative results published | n/a | n/a | n/a | Yes |

## 7. Legal and licensing notes

- Patent publications surfaced on automated technology migration through identified integration patterns, on LLM-based code standardisation, and on integration-flow export/import and modelling. I did **not** analyse their claims.
- Recommendation: briefly discuss this with your legal adviser. The project is open research with public sources and synthetic data, which is likely lower risk, but any later commercial service built on it deserves a proper check.
- Camel Kit, Arazzo and the Camel project are open source under their own licences. Using them as baseline or building blocks requires checking the exact licences. The Arazzo specification repository was reported under Apache-2.0.
- Commercial products named here (Workato AIRO, TCS CodePlus, Boomi Bridge) are described from public pages only. Do not reproduce their content.

## 8. Implications for the project

1. **Reframe the claim.** The research question is no longer "can AI migrate Mule to Camel?" (Camel Kit already tries this). It is: **"Is a formal, open, platform-neutral model sufficient for an AI that has never seen the source to rebuild it, and does that model stay useful as things change?"**
2. **Add a baseline condition.** Run the same public project through Camel Kit directly (source → Camel) and compare results with the CIM route (source → CIM → Camel) using the same conformance tests. This turns a demo into a comparison and tests whether the CIM adds anything over a good direct tool.
3. **Evaluate Arazzo as the flow layer** and record the decision in `docs/decisions/`. Reuse where it fits; extend where it does not.
4. **Allow AI-2 access to target-side knowledge.** The barrier concerns the *source*. Grounding in the Camel component catalog (as Camel Kit does through its MCP servers) is target documentation and should be explicitly allowed, and logged, in the experiment protocol.
5. **Revisit the success threshold.** The proposed 90% conformance pass rate is plausible for a small, simple public project, but the LegacyTranslate result shows how low pass rates can be in harder settings. Report results **by complexity tier** (simple / medium / complex) rather than as a single number. Keep the threshold, but state which tier it applies to before any run.
6. **Treat Camel as a favourable target, and plan a second one.** A Workato (AIRO) target is a natural extension, since it also tests neutrality and links to an existing market need.
7. **Commercial reality check.** Tools that convert Mule to a given target are becoming commodity, with open-source and vendor options. Value is likely to sit in judgement and assurance: discovery, model review, test design, validation, and complexity assessment, as well as vendor-neutral advice. Workato also runs its own migration programme with an integrator partner, so a pitch of "my tool" to a Workato-bound client is weak; a pitch of "independent validation and rescue by a senior specialist" is stronger.
8. **Cite and learn from existing work.** The Confirmed / Inferred / Unknown scheme in Camel Kit, the per-source reference files in the Gravitee skill, and the hybrid LLM-deterministic patterns from Bloomberg are all worth studying before the schema is fixed.

## 9. Proposed changes to `00-vision.md`

- Section 3 (Hypothesis): add a sentence stating that the claim concerns *sufficiency of a neutral model*, not AI migration in general.
- Section 4 (Goals): add **G7. Compare the CIM route against a direct source → target baseline (Camel Kit).**
- Section 9 (Risks): update the prior-art row from "risk" to "mitigated: see `05-prior-art-survey.md`", and add a row for "the CIM adds no measurable value over a direct tool".
- Section 12 (Exit criteria): tick the prior-art survey item once this document is accepted.

## 10. Open questions

- Does Arazzo, extended with a small profile, cover enough of the flow layer to avoid a separate flow language?
- Is Camel Kit stable and licensed in a way that allows use as a published baseline?
- Which public MuleSoft projects are rich enough to exercise error handling, mappings and batching, and also allow redistribution?
- Are there other open-source or academic migration tools for Mule or similar platforms that this survey missed?
- Does a prior academic neutral integration model (such as the Guaraná DSL or BPMN-based IFlow) offer a schema worth adopting or aligning with?

## 11. Sources

Camel Kit
- https://camel.apache.org/camel-kit/next/index.html
- https://camel.apache.org/camel-kit/next/migration.html
- https://camel.apache.org/camel-kit/next/migration-mulesoft.html
- Pull request proposing a DataWeave → DataSonnet transpiler for Camel: https://github.com/apache/camel/pull/22157

Workato and others
- https://docs.workato.com/en/airo
- https://www.workato.com/the-connector/move-off-mulesoft-tibco-ai-migration/
- https://www.workato.com/migrate
- https://marketplace.boomi.com/solutions/boomi-bridge-migration
- https://marketplace.boomi.com/solutions/levelshift-groovy-converter-agent
- https://levelshift.com/services/enterprise-integration/boomi/mulesoft-to-boomi-accelerator
- https://wso2.com/integration-platform/docs/saas/migrate/from-mulesoft
- https://documentation.gravitee.io/gravitee-gamma/api-management/migrate/plan-a-gateway-migration
- https://tray.ai/blog/migrate-from-workato/

Standards
- https://spec.openapis.org/arazzo/latest.html
- https://www.openapis.org/tag/arazzo
- https://github.com/OAI/sig-workflows

Research
- https://arxiv.org/abs/2501.06972 (Google)
- https://arxiv.org/pdf/2611.05457 (Bloomberg)
- https://arxiv.org/pdf/2603.14054 (LegacyTranslate)
- https://arxiv.org/html/2506.10984v1
- https://arxiv.org/abs/2504.08490 (Pesl)
- https://repositorio.iscte-iul.pt/bitstream/10071/25705/1/article_76172.pdf (Guaraná)
- https://link.springer.com/content/pdf/10.1007/978-3-319-19069-3_29.pdf (BPMN-based integration modelling)

Patent publications that surfaced (claims not analysed)
- US 12,561,118 (automated technology migration)
- US 12,455,736 (standardising enterprise code through LLMs)
- US 9,406,040 and US 9,778,966 (integration-flow exception modelling)

## 12. Change log

| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-12-17 | First draft |
