# Products and research instruments

## Patchward Lite
**AVAILABLE — standalone source release 0.1.0.** The scope is reconciliation of a structured report's exact quoted lines against a selected full commit in a trusted complete local SHA-1 Git repository. It checks references, not the assessment. A receipt is not signed, does not establish test execution or semantic correctness, and is not a gate. The accepted source candidate was qualified on Linux amd64 with Go 1.23.2 and Git 2.47.3. Other platforms and agent hosts are not qualified. No package-registry distribution or automatic CI gate is implied. Product-specific commands and format are in the [Lite repository](https://github.com/patchward/lite).

## fa-patchward
**OBSERVED — existing research instrument.** Measures silent false-accept in an ungated public-benchmark workflow using a benchmark reference-test proxy. The rate is wrong shipped divided by correct plus wrong shipped; abstains and apply failures are reported separately. Historical per-task study rates use their own denominator. The documented workflow requires the public Docker evaluator for fresh predictions and is characterized by the author as day-scale work, not a measured duration or SLA. The complete live-agent public-benchmark chain has not been independently qualified end-to-end, and no named model integration is certified here. It is a measurement tool, not a gate or private-repository correctness evaluator. [Instrument and instructions](https://github.com/kolesnikov-arch/patchward/blob/44f45731603bebfd4d07a222e17a9b9af1d0059e/self-check/README.md); [limits](https://github.com/kolesnikov-arch/patchward/blob/44f45731603bebfd4d07a222e17a9b9af1d0059e/self-check/WHERE_THIS_STOPS.md).

## patchward-check
**OBSERVED — existing auxiliary utility.** Reads diffs for changed, removed or suppressed test expectations. It does not run tests or block changes. Historical Study #1 reported LLM-rated pass-1 precision of 6.9%; recall was not established. See [Research](RESEARCH.md) for both passes, label limitations and uncertainty. That figure is not a defect rate or a Lite result. Use for human inspection, not a CI alarm. [Tool documentation](https://github.com/kolesnikov-arch/patchward/blob/44f45731603bebfd4d07a222e17a9b9af1d0059e/check/README.md).

## Research and Trust Cases
**OBSERVED** published research: see [Research](RESEARCH.md). Any future synthetic conformance pilot would be a separate, finite exercise, not a representative benchmark or an available dataset unless explicitly published. Any future migration of Measure or Check requires separate qualification, provenance/license review and admission.

## Controlled AI Delivery

**ADVISORY SERVICES — private implementation.** Separately scoped engineering advisory work for teams considering AI delivery policy, evidence quality, review boundaries and decision authority. Implementation is not distributed with the public tools. The [published measurement protocol](https://github.com/kolesnikov-arch/patchward/blob/44f45731603bebfd4d07a222e17a9b9af1d0059e/MEASUREMENT_PROTOCOL.md) is a separate historical method, not a feature of Lite or fa-patchward.

### AI Coding Delivery Audit — Evidence & Admission Diagnostic

**Your AI coding pipeline can be green — and still be wrong.**

A practical, evidence-based diagnostic for CTOs, engineering directors, platform engineering and AI enablement teams using AI coding agents. The central question: what does the available evidence actually establish about the specific change being accepted?

#### Scope and approach

Start with one team, one repository, one representative AI-assisted PR-to-admission workflow and up to two recent change cases. Agree the decision owner, exact revisions, access boundaries and the evidence required for the decision. Trace requirements, changes, reviews, tests, artifacts and admission decisions; assess whether existing CI and review controls already provide the necessary assurance. Independent functional checks are performed only when explicitly authorized and feasible. Read-only by default, with sanitized artifacts and client-perimeter work preferred.

#### What the client receives

- An evidence inventory and documented coverage limitations.
- A requirements-to-tests-to-revision traceability map.
- A findings register with evidence references, observations, consequences, confidence and unknowns.
- A prioritized set of recommendations, including operational costs and false-block trade-offs where supported.
- A 60-minute executive readout and next-step options.

A concrete findings package — not a governance lecture. Reproduction notes or a prototype admission gate are conditional on demonstrated need, access, authorization and separate agreed scope. A finding-free or inconclusive review can be a valid outcome. No guaranteed defect discovery, penetration testing, compliance certification, production deployment or assurance of correctness is included.

#### Start a conversation

Bring one real repository. Let's see what "green" actually proves.

Start with a free 15–20 minute fit conversation about your workflow and one admission decision. The engagement scope and fixed fee are agreed after qualification. Do not send source code, credentials or confidential evidence by email or social-media DM before an appropriate handling agreement.

**Dmitriy Kolesnikov — Solution & Enterprise Architect | AI Coding Evaluation**

- LinkedIn: [dmitriy-kolesnikov-631b67169](https://www.linkedin.com/in/dmitriy-kolesnikov-631b67169/) — message **AUDIT**.
- Email: [kolesnikov.arch@gmail.com](mailto:kolesnikov.arch@gmail.com?subject=AI%20Coding%20Delivery%20Audit).
- Public research: [Independent Verification as a Measurable Property of AI Coding Pipelines](https://doi.org/10.5281/zenodo.21721311) and [research evidence and limitations](RESEARCH.md).

The public research is background evidence, not a claim of client outcomes or a guarantee of audit effectiveness.
