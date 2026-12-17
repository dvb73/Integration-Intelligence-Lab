# Integration Intelligence Lab

> Can an integration be described so completely, in an open and platform-neutral model, that an AI which has **never seen the original code** can rebuild it, and keep it in sync when it changes?

This project is an open experiment. It explores whether open standards plus a thin, purpose-built layer can serve as a **Common Integration Model (CIM)**: a durable, machine-readable description of an integration that is independent of any integration platform.

**Status:** early-stage / work in progress. Nothing here is production-ready, and the results are not yet known. The point of the project is to find out, and to publish the answer honestly, whatever it is.

---

## Why this exists

Enterprise integrations tend to outlive the people who built them. When a team has to migrate to a new platform, or when a complex integration becomes too hard to change safely, the same problems appear:

- Documentation is missing, outdated, or describes intent rather than actual behaviour.
- The real logic is buried in platform-specific artefacts (flows, mappings, error handlers, schedules).
- Nobody can answer "what breaks if we change this?" with confidence.
- Migration means re-discovering everything the old platform did implicitly.

AI can write code and documents quickly. The open question is whether it can do so **reliably enough** for integration work, and what the source of truth should look like so that it can.

## The hypothesis

> If the CIM is complete enough, then a second AI that only reads the CIM can build a functionally equivalent integration on a different platform, and a change made to either side can be traced and applied through the model.

## The experiment

Two AI roles with a strict information barrier between them:

```
                 ┌────────────────────────┐
  Public         │  AI-1  "Extractor"     │
  MuleSoft  ───► │  reads the source      │
  project        │  writes the CIM        │
                 └───────────┬────────────┘
                             │  CIM only (no source code crosses this line)
                             ▼
                 ┌────────────────────────┐
                 │  AI-2  "Builder"       │
                 │  reads only the CIM    │ ───►  Apache Camel
                 │  writes the target     │       implementation
                 └───────────┬────────────┘
                             │
                             ▼
                 Shared conformance tests run against
                 BOTH the original and the rebuilt integration
```

Then a **change experiment**:

1. **Forward:** change the CIM, let AI-2 apply it in Camel, verify with tests.
2. **Reverse:** change the original MuleSoft project, let AI-1 re-extract the CIM, review the *diff*, and let AI-2 update Camel.

The experiment is only meaningful if the information barrier is real and if "it works" is defined by tests written **before** generation, not by inspection afterwards.

---

## The Common Integration Model

The CIM deliberately reuses existing standards wherever they fit, and adds only what they do not cover.

| Concern | Standard / approach |
|---|---|
| Synchronous API contracts | [OpenAPI](https://www.openapis.org/) |
| Asynchronous / event contracts | [AsyncAPI](https://www.asyncapi.com/) |
| Event envelope | [CloudEvents](https://cloudevents.io/) |
| Routing & transformation vocabulary | [Enterprise Integration Patterns](https://www.enterpriseintegrationpatterns.com/) |
| **Flow, mappings, error handling, non-functionals, tests** | **CIM schema (this project)** |

### What the open standards do *not* cover

OpenAPI, AsyncAPI and CloudEvents describe interfaces and events. EIP gives a shared vocabulary. None of them capture the behaviour in between, which is exactly where migrations fail. The CIM therefore adds a layer for:

- flow orchestration and pattern usage
- declarative **mappings**, always paired with input → expected-output examples
- error handling, retries, dead-letter behaviour
- idempotency, ordering, transactions
- schedules, batching, timeouts
- security *references* (never secrets)
- explicit **assumptions** and **unknowns**
- embedded **conformance tests**

### Design principles

1. **What, not how.** The CIM states what the integration does, not how a specific platform does it. Platform-specific behaviour must not leak into the model.
2. **AI-readable.** Short, unique ids; a plain-language `intent` on every element; consistent structure; small files.
3. **Honest about uncertainty.** Anything not known or not extractable is recorded under `unknowns`, never guessed.
4. **Traceable.** Every statement in the model should point back to its source artefact.
5. **Testable.** A model without tests is a description; a model with tests is a specification.
6. **Validated, not trusted.** The schema is machine-validated in a loop: generate → validate → correct.
7. **Open.** Built on open standards, published in the open.

### Illustrative sketch (not the final schema)

```yaml
integration: order-sync
version: 0.1
sources:
  - id: src-orders
    intent: "Receive new orders from the web shop"
    contract: openapi/orders.yaml#/paths/~1orders/post
    trigger: http
flow:
  - id: step-validate
    intent: "Reject orders without a customer or with a non-positive amount"
    pattern: message-filter
    rule: "amount > 0 and customerId present"
    on_fail: { action: dead-letter, destination: dlq-orders }
  - id: step-map
    intent: "Translate the shop order into the ERP order format"
    pattern: message-translator
    mapping_ref: mappings/order-to-erp.yaml
  - id: step-deliver
    intent: "Create the order in the ERP"
    pattern: request-reply
    target: { contract: openapi/erp.yaml, op: createOrder }
    retry: { attempts: 3, backoff: exponential }
nonfunctional:
  idempotency_key: orderId
  timeout_ms: 5000
assumptions: []
unknowns: []
trace:
  - element: step-validate
    source: src/main/mule/orders.xml#L42-58
tests:
  - id: t1-happy-path
    input: tests/t1-in.json
    expect: tests/t1-out.json
```

---

## Repository structure

```
Integration-Intelligence-Lab/
├── README.md
├── LICENSE
├── docs/
│   ├── 00-vision.md                 # Goals, non-goals, hypothesis
│   ├── 01-cim-specification.md      # The CIM, written for humans and AI
│   ├── 02-experiment-protocol.md    # Information barrier, logging, rules
│   ├── 03-evaluation-metrics.md     # What is measured and how
│   ├── 04-source-selection.md       # Criteria and choice of public projects
│   └── decisions/                   # Architecture decision records (ADRs)
├── schema/
│   ├── cim.schema.json              # JSON Schema for the CIM
│   ├── mapping.schema.json          # Schema for declarative mappings
│   └── examples/                    # Valid and invalid example models
├── sources/                         # Public source integrations (with licenses)
│   └── <project-name>/
│       ├── SOURCE.md                # Origin, license, version, why chosen
│       └── ...                      # Original project files (e.g. MuleSoft)
├── models/                          # CIM output for each source
│   ├── handwritten/                 # Phase 1: reference models written by hand
│   └── generated/                   # Phase 2: models produced by AI-1
├── targets/
│   └── camel/                       # Phase 3: builds produced by AI-2
│       └── <project-name>/
├── tests/
│   ├── conformance/                 # Shared tests: input, expected output, errors
│   ├── runners/                     # Run tests against source and target
│   └── fixtures/                    # Test data (synthetic only)
├── prompts/
│   ├── extractor/                   # AI-1 prompts and instructions
│   └── builder/                     # AI-2 prompts and instructions
├── tools/
│   ├── validate/                    # CIM schema validation and linting
│   ├── barrier/                     # Packages the CIM-only input for AI-2
│   └── diff/                        # Semantic diff between CIM versions
├── experiments/
│   └── <run-id>/                    # One folder per run
│       ├── config.md                # Models, versions, settings, date
│       ├── logs/                    # Prompts, outputs, human interventions
│       └── results.md               # Metrics and observations
└── reports/                         # Published findings
```

> The structure is a starting point and will evolve with the experiment. Changes are recorded in `docs/decisions/`.

---

## Phases

Each phase has an explicit exit criterion. The project does not move on until it is met, or until the project documents why it was dropped.

### Phase 0: Foundations and scoping
- Define goals, non-goals and the hypothesis (`docs/00-vision.md`).
- Define the experiment protocol and the information barrier.
- Select 1-3 public source projects against explicit criteria: license permits use, runs locally, realistic complexity, available test data or testable behaviour.
- Survey existing approaches and tooling to position this work honestly.

**Exit:** protocol and metrics are written; at least one source project is selected and documented.

### Phase 1: Common Integration Model v0.1
- Hand-write reference models for three integrations of increasing complexity (simple REST proxy; event plus transformation; flow with error handling and batching).
- Derive the JSON Schema from these, and build a validator.
- Write the CIM specification so that it is readable by both humans and AI, with complete worked examples.
- Write the conformance tests **before** any generation.

**Exit:** three reference models validate against the schema, with tests that pass on the originals.

### Phase 2: Extraction (AI-1)
- AI-1 reads the public MuleSoft project and writes the CIM.
- Loop: generate → schema-validate → correct.
- Compare against the hand-written reference models.
- Record all `unknowns` and every human intervention.

**Exit:** a validated CIM for each source project, with measured completeness against the reference.

### Phase 3: Generation (AI-2)
- Package the CIM through the information barrier (CIM and referenced contracts only).
- AI-2 builds the Camel implementation without access to the source.
- Verify the barrier: nothing from the source may be reachable by AI-2.

**Exit:** a Camel implementation that builds and runs.

### Phase 4: Verification
- Run the shared conformance tests against both the original and the Camel build.
- Analyse failures: model gap, AI error, or test error?
- Improve the CIM where it was the cause, and document the change.

**Exit:** reported test-pass rate and a classified list of every divergence.

### Phase 5: Change experiments
- **Forward:** change the CIM, regenerate or update Camel, re-run tests.
- **Reverse:** change the MuleSoft project, re-extract, review the CIM diff, update Camel, re-run tests.
- Measure the size of the change, the effort and the regressions.

**Exit:** both directions evaluated, with an honest assessment of what held up and what did not.

### Phase 6: Report and publish
- Write the findings, including negative results and limitations.
- Publish the CIM specification and schema as a versioned release.

**Exit:** a public report with reproducible experiment logs.

### Phase 7: Extensions (optional, decided after Phase 6)
- A second target platform to test platform-neutrality.
- Additional source platforms.
- Impact analysis on top of the CIM (dependency graph across integrations).
- Documentation generation from the CIM.

---

## How results are measured

| Metric | Question it answers |
|---|---|
| Schema validity | Does the generated CIM conform to the schema? |
| Reference completeness | How much of the hand-written reference did AI-1 capture? |
| Unknowns ratio | How much could not be determined from the source? |
| Conformance pass rate | Does the rebuilt integration behave the same on shared tests? |
| Divergence classification | Are failures due to model gaps, AI errors, or test errors? |
| Human interventions | How often, and why, was a person needed? |
| Change fidelity | Was a change applied correctly, with no unintended side effects? |
| Cost and effort | Tokens, time, review effort per integration |

Results are reported for each run, with the AI model and version used, so that they are reproducible and comparable.

---

## Ground rules

- **No confidential material.** Only public projects and synthetic data are used. Nothing from any employer or client is included in this repository.
- **Respect source licenses.** Each source project is documented in its `SOURCE.md` with origin and license.
- **No secrets.** The CIM describes security by reference only.
- **Negative results are results.** If the hypothesis fails, the report will say so and explain where.
- **Reproducibility.** Every experiment run records the models, versions, prompts and settings used.

## Limitations (known up front)

- Results from public sample projects may not generalise to large enterprise landscapes.
- Apache Camel is EIP-native, so the translation from a flow-based source is close to 1:1. This is a favourable target and does not prove platform-neutrality on its own (see Phase 7).
- AI output is non-deterministic. Conclusions rely on repeated runs and test results, not single successes.

## Contributing

Feedback, critique and contributions are welcome, especially on:
- gaps in the CIM (behaviour it cannot express)
- additional public source projects
- better conformance tests
- prior art and related work

Please open an issue to discuss before submitting larger changes.

## License

To be decided before the first release. Proposed: Apache-2.0 for code and tooling, and CC BY 4.0 for the specification and documentation.

## Author

Danny van Beekum, integration architect and team lead.
Contact: via GitHub issues or LinkedIn.
