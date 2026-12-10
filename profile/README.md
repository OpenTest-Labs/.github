<p align="center">
  <img src="./assets/opentest-brand-loop-256.png" width="144" alt="OpenTest brand test-loop icon" />
</p>

# OpenTest

OpenTest is a modular ecosystem for laboratory optical-module testing. Its repositories deliberately separate reusable business services, identity and authorization, diagnostics, package and deployment delivery, instrument integration and its driver-facing MCP host, optical-path design, read-only transceiver interpretation and its CMIS read/write access package, a CMIS desktop analyzer, deterministic measurement algorithms, the frozen test-case contract SDK, the results domain and its event contracts, the server-side test control plane, the on-bench test runner, the operator shell, MES integration adapters, and the labs workflow line, around governance, standards, skills, and brand assets.

The ecosystem currently advances through three routes that share one foundation and one set of domain owners:

| Route | Purpose | Repositories | Status |
| --- | --- | --- | --- |
| **A · Delivery mainline** | The production path: plan on the server, execute on the bench, record results, control packages and hosts. | Test Control, Test Runner, Test Results, Studio, Delivery, Identity, Diagnostics, MES | Active. Authentication and run writeback are proven end to end on the demo bench; deployment and CI hardening continue. |
| **B · Conversational and plan-driven testing** | An LLM-led authoring and execution route: conversation becomes a deterministic workflow, and workflows are driven by canonical TestPlans. | BenchPilot, Test Workflow, AITesting | Labs. BenchPilot passed its first acceptance stage on the documented read-only device path; AITesting validates plan phases and package execution against a fake device. |
| **C · Instrument host** | Let coding agents mount, inspect, and safely operate real instruments through MCP while a human keeps approvals and audit. | Instruments, Instruments Host | Active local tool. MSI, MCP bridge, grants, and audit exist; remote aggregation is opt-in. |

It is not a monorepo. Each project owns its source code, releases, architecture decisions, risks, and detailed design documents. Identity, control, delivery, diagnostics, execution, and results are owned by focused services.

## Three routes at a glance

The organization-profile diagram follows the OpenTest architecture-diagram standard: 16:9 white canvas, brand red for the critical path, English above Chinese in each module, and no title bar, footer, or logo. Solid arrows are runtime data or control flow; dashed arrows are shared dependencies on published contracts.

![OpenTest three routes: delivery mainline, workflow labs route, and instrument host](./assets/opentest-org-three-routes.png)

The same layout data produces the 1600 × 900 source pages and the 3200 × 1800 PNG exports; the editable sources are maintained internally.

Each route composes published contracts rather than another repository's source. Route A runs plan → execute → record on the bench and remains the only route with final pass/fail authority. Route B turns conversation into a deterministic workflow, packages it as an immutable `.bpkg`, and executes it from a canonical TestPlan shape; it stays in `labs/` until promoted. Route C mounts the same Instruments drivers in a local host and exposes them to coding agents over MCP, with approvals, time-boxed grants, and audit.

### How the routes stay separate

- **One domain owner per concept.** Route B consumes the same Instrument, Algorithm, and SDK contracts as Route A. It does not create a second owner for plans, results, or product disposition.
- **AITesting is not a control plane.** It reads the canonical TestPlan shape published by Test Control, binds cases to frozen workflows, and reports execution and specification results. It does not replace plan authoring, admission, or run summaries.
- **BenchPilot is an authoring and replay experiment.** Conversation produces an editable flow; replay does not require an LLM. It stays in `labs/` until its promotion criteria are met.
- **Instruments Host adds no driver semantics.** It mounts `OpenTest.Instruments` drivers, keeps a local-only listener by default, and requires explicit write approval with time-boxed grants and a JSONL audit trail.
- **The mainline keeps final authority.** Final pass/fail sequencing, result persistence, package lifecycle, and deployment remain with Test Runner, Results, Delivery, and Control respectively.

### Contract flow

Governance and Labs are context groups; integration happens through published packages and stable contracts, not source-code coupling. Domain projects publish focused capabilities. The Test Control plane owns test plans, recipes, Bench/TestCell configuration, admission, and run summaries, and references Delivery releases instead of duplicating package lifecycle. Delivery owns package registration, immutable releases, artifact content, managed hosts, and deployment batches. The Runner owns on-bench execution: it consumes versioned bench snapshots offline-first, resolves the package from Delivery, replays run results through a file outbox, and writes results into the Results domain. Studio composes Control, Delivery, Diagnostics, Results, and Identity through their application contracts and HTTP APIs. Final pass/fail sequencing remains with the Runner. Instruments publishes driver packages and a shared-lab host; OpenTest.Instruments.Host mounts those drivers locally and exposes them to coding agents over MCP, with human write approval and audit, and no public network listener.

## Evolution

The ecosystem moved from one all-in-one implementation to focused, contract-versioned repositories, then added the test-platform pair, and is now exploring an agent-facing authoring and device-access layer around the same core.

![OpenTest evolution from the foundation era to domain split, test platform pair, agent era, and convergence](./assets/opentest-org-evolution.png)

| Stage | What changed | Evidence |
| --- | --- | --- |
| Foundation era | A single implementation mixed platform services, device access, and test execution. | `opentest.foundation`, now archived. |
| Domain split (2026-10) | Capabilities were extracted into focused repositories with explicit ownership and published contracts; source sharing was replaced by package versioning, and the test-case authoring surface froze at `OpenTest.Test.Case.Contracts` 1.0.0. | ADR-0002, ADR-0003, ADR-0004; ecosystem boundaries; enforced API lock. |
| Test platform pair (2026-10 → 2026-11) | Test Control became the server-side authority for plans, recipes, Bench/TestCell, and admission; Test Runner became the on-bench executor and final decision point; Results, Delivery, and Studio took their own domains. | ADR-0003, ADR-0005; Control `Runner.Contracts`; Runner package loader and outbox. |
| Agent era (2026-11) | Instruments Host exposed drivers to coding agents over MCP; BenchPilot, Test Workflow, and AITesting split conversational authoring from the shared deterministic workflow kernel. | Instruments Host approvals, grants, audit, MSI; Workflow kernel and `.bpkg`; AITesting plan phases. |
| Convergence (next) | Route B promotes into delivery only when its promotion criteria and boundary review pass; the workflow kernel becomes a composition option for the Runner, not a parallel decision owner. | BenchPilot promotion criteria; Workflow package plan. |

## Future planning

Planning is tracked per route and per repository; the table states direction, not released scope. Detailed scope, decisions, and acceptance criteria are recorded in the owning repository when work is approved.

![OpenTest roadmap by route and horizon](./assets/opentest-org-roadmap.png)

| Horizon | Route A · mainline | Route B · workflow | Route C · instrument host |
| --- | --- | --- | --- |
| **Now** | Merge and CI-gate the Runner cockpit branch; wire Runner result delivery to the authenticated Results submission API; rebuild and verify the Docker deployment; add Diagnostics to the end-to-end harness. | Keep the BenchPilot device loop stable on physical hardware; measure token budget and capability filtering; finish run-history and audit browsing; continue AITesting plan and `.bpkg` conformance. | Harden the local approval, grant, and audit surface; keep the MSI and agent configuration wizard current; validate read-only sampling and I2C diagnostics. |
| **Next** | Extend permission grants to role and tenant providers; browser-verified Studio management flows; Results authentication on read APIs; deployment evidence on every release. | Publish Test Workflow packages to the organization feed with pinned versions; finish the shared skill and procedure surface; complete the promotion checklist for `code/`. | Optional remote aggregation across hosts with device-side grants; clearer diagnostics for agent-facing tool schemas. |
| **Later** | A single composed execution pipeline where the Runner may embed the workflow kernel while retaining final pass/fail and result ownership. | Promote the workflow route into delivery, with the Runner as the composing host and Control as the plan source of truth. | Wider lab rollout of the host as the standard driver-development and agent-operation surface. |

### Promotion criteria for the workflow route

A labs route moves into `code/` only after its repository-level criteria are met and the cross-project boundary is reviewed in the organization architecture repository (`opentest.architecture`). BenchPilot currently requires: a stable full chain with a physical instrument for at least two weeks, operational capability filtering and token-budget measurement, a converged override list from real misclassification review, maintained standards reference and CI gates, and a recheck of naming and Runner contract boundaries.

## Repositories

Every capability described above is its own repository with one domain owner. Only these two are public today:

| Public repository | What it holds |
| --- | --- |
| [`.github`](https://github.com/OpenTest-Labs/.github) | Organization-level files: this profile, the organization's community health files, and its repository templates. |
| [`opentest.brand`](https://github.com/OpenTest-Labs/opentest.brand) | Brand identity and visual assets: the locked glyph, production size sets, application icons, and usage guidance. |

The rest of the ecosystem is private at this stage. It follows the same three-route structure, and each repository documents its own responsibilities and deliberate boundaries:

- **Route A · delivery mainline:** Identity, Diagnostics, Delivery, Instruments, Optics Path, Optics Transceiver and the CMIS analyzer, Algorithms, the Test Case SDK, Results, Control, Runner, Studio, and MES.
- **Route B · conversational and plan-driven testing:** BenchPilot, Test Workflow, and AITesting, with the executable test-case demo set.
- **Route C · instrument host:** the Instruments Host application, which mounts the Instruments drivers.
- **Governance, knowledge, and assets:** the architecture repository, the standards knowledge base, and the shared development skills.

## Retired repositories

Earlier implementations were consolidated into the repositories above: the original all-in-one implementation, the pre-Results storage adapters, the connection-string encryption helpers, and the frozen legacy test bench. They are archived and no longer part of the active ecosystem.

## Tooling direction

Small, single-purpose developer and desktop tools normally live with the domain they explain or validate. Cross-domain orchestration, integrated regression, and system-level validation belong to the test platform pair: Test Control for plan and configuration authority, Test Runner for on-bench execution and final decisions. Delivery carries the package and deployment lifecycle that the pair consumes.

The current sequence — record parity, delivery pipeline, Runner execution closure, MES implementation, and governance completion — is tracked in the testing-domain delivery roadmap in `opentest.architecture`. The labs route is tracked separately until it is promoted.

| Project | Planned focused tooling |
| --- | --- |
| OpenTest.Algorithms | A scriptable algorithm CLI, a result-explanation workbench, and golden-fixture/method-version difference review. |
| OpenTest.Optics.Transceiver | A developer fixture tool that imports sanitized CMIS-DUMP memory images, and (later) a read-only snapshot inspection harness. |
| OpenTest.Test.Results | Results CLI operations, ingestion diagnostics, performance baselines, and export tooling. |
| OpenTest.Delivery | Package documentation inspection, artifact integrity checks, and deployment dry-run/rollout tooling. |
| OpenTest.Test.Runner | Test-case package loading, execution kernel, on-bench sequencing, and final pass/fail authority for bench execution. |
| OpenTest.Test.Control | Test plans, immutable recipe releases, Delivery release references, Bench/TestCell configuration, admission, and run summaries. |
| OpenTest.Test.Studio | Navigation and read-only composition of Control, Delivery, Diagnostics, Results, and Identity. |
| OpenTest.Instruments.Host | Local MCP device surface for coding agents, time-boxed write grants, audit review, and optional remote aggregation. |
| OpenTest.Test.Workflow | Shared workflow contracts, deterministic kernel, package format, and skill surface for the labs route. |

These are planning directions, not released components. Their detailed scope, implementation decisions, and acceptance criteria are recorded in the relevant project repository when work is approved.

## Documentation and governance

- Durable, project-specific decisions belong in that repository's `docs/design/`, `docs/adr/`, and `docs/ledger/` records.
- Decisions that affect more than one repository belong in `opentest.architecture`.
- Shared engineering rules live in the versioned `opentest.standards` knowledge base; each maintained repository pins its adopted revision in `docs/standards-reference.md` and records any approved project-specific deviation in its ledger.
- A cross-project capability should depend on published contracts or stable interfaces, not another repository's internal implementation details.
- A labs route does not become a delivery route by usage; it moves to `code/` only through its promotion criteria and a reviewed boundary update in `opentest.architecture`.
- Workspace layout and repository naming follow `opentest.standards` ADR-0001; published package identity rules follow ADR-0002 and ADR-0003.

## Brand

The OpenTest glyph is locked: do not alter its shapes, proportions, or red status dot. Production assets and usage guidance live in [opentest.brand](https://github.com/OpenTest-Labs/opentest.brand).