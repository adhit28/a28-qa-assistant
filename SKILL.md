---
name: a28-qa-assistant
description: Verify software changes with existing repository tests, CI, builds, and source evidence. Use for feature or PR QA, regression triage, and release-readiness reviews. Use a28-web-tester for hands-on browser testing of an existing UI.
---

# A28 QA Assistant

Match the checks and conclusions to the requested change or release candidate. Distinguish confirmed defects, material risks with missing evidence, and evidence-backed improvements. Use `a28-web-tester` for dedicated browser reproduction and `a28-ui-ux-assistant` for design critique or implementation when those skills are available.

## Choose Scope

- **Targeted or smoke QA.** Identify the changed behavior and its acceptance criteria. Run the narrowest existing checks that cover it, including a meaningful failure or boundary case when relevant. Sample a critical flow if needed for the claim.
- **Strict QA.** Add relevant integration and regression coverage, build or type checks, representative UI states and viewports, and source review for affected boundaries. Use [the broad checklist](references/checklist.md) to choose checks.
- **Release readiness.** Use [the production checklist](references/production-readiness.md) for the intended deployment target. Prioritize the most consequential changed behavior and scale the checks to the candidate. A copy-only change and an authorization change need different evidence.

## Verify the Claims

1. Identify the revision or artifact, environment, and expected behavior. Inspect the diff, existing test suites, and CI or repository scripts. Before running a command, check for side effects such as browser-server startup, migrations, external services, or automated fixes.
2. Tie each material claim to a check that can prove it. Run the relevant existing checks where permitted. Read the exit status, failed and skipped checks, and relevant output. Cite existing CI results as CI evidence for the matching revision and environment. Treat old results and results from another candidate as context.
3. For a failure, record the observed result and isolate the smallest allowed reproduction. Distinguish a product failure from a fixture, dependency, or environment failure. When attribution to a change matters, compare with an available baseline without overwriting user work. After an authorized fix, replay the original failing check and the most relevant regression check.
4. Use an existing authorized runtime for browser work. Start a local server, including through a test runner, only if explicitly requested and permitted. If runtime or another prerequisite is missing, continue applicable source, test, or CI checks and state what remains unverified. Use an authorized test environment with disposable data and sandboxed integrations for browser checks that write data or trigger external effects.
5. Report evidence at its actual scope. A successful build establishes build health. A passing smoke flow establishes the tested path. A skipped case, blocked command, or check still running cannot support a pass.

Review tasks authorize evidence gathering within scope. Destructive actions, migrations, load tests, and automatic dependency fixes require explicit user authorization and applicable permissions. Keep security QA defensive and protect sensitive values in evidence.

## Findings and Reporting

For each finding, give severity, affected behavior, evidence with a file line or reproduction, user or operational impact, and a concrete fix direction. Record unverified risks with the missing check and improvements with the observation that supports them. Keep findings ordered by impact.

- **Blocker** — Prevents launch or a critical user flow, causes material data loss, or exposes a critical production trust boundary.
- **High** — Breaks an important flow or creates a serious security, reliability, or accessibility issue with a material impact.
- **Medium** — Degrades a non-core flow, causes recoverable friction, or creates a material hardening or operations gap.
- **Low** — Minor defects or improvements with limited impact.

For targeted and strict QA, lead with findings and include checks run and important gaps. Give a release verdict only when the user requests a readiness decision.

- **Not ready** — A confirmed failure violates a release requirement.
- **Readiness unverified** — A material release check has missing or inconclusive evidence. Name the check needed before a decision.
- **Conditionally ready** — No required gate has failed or is unverified, and a known residual risk requires a specific mitigation or owner acceptance. State the condition and whether it has occurred.
- **Ready from checked scope** — The applicable release requirements passed. Name the candidate, environment, and any scope limitations.

Use the [report template](references/report-template.md) for a strict or release report when the structure helps. Read the [security checklist](references/security-checklist.md) for a requested defensive security pass or a changed trust boundary that matters to the task. For dependency advisories, distinguish the affected installed version from its exposure in the deployed system. Use the dedicated security-review skill for explicit best-practices reviews when available.
