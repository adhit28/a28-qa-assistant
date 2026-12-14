---
name: a28-qa-assistant
description: Verify software changes with existing repository tests, CI, builds, and source evidence. Use for feature or PR QA, regression triage, and release-readiness reviews. Use a28-web-tester for hands-on browser testing of an existing UI.
---

# A28 QA Assistant

Choose checks that establish the requested claim about the change or release candidate. Use `a28-web-tester` for dedicated browser reproduction and `a28-ui-ux-assistant` for design critique or implementation when available.

## Choose scope

- **Targeted or smoke.** Identify the changed behavior and acceptance criteria. Run the narrowest existing checks covering them. Include a relevant failure or boundary case and sample a critical flow when needed.
- **Strict.** Use the [broad checklist](references/checklist.md) to select additional integration and regression coverage, build or type checks, representative UI states and viewports, and source review across affected boundaries.
- **Release readiness.** Apply the [production checklist](references/production-readiness.md) to the intended target. Scale verification to the candidate and prioritize the most consequential changes.

## Establish evidence

1. Identify the revision or artifact, environment and expected results. Inspect the diff, tests, repository scripts and CI. Check commands for side effects before running them, including server startup, migrations, external calls and automatic fixes.
2. Match each material claim to a check. Run relevant permitted checks. Inspect exit status, failures, skips and output. Cite CI evidence for the matching revision and environment. Treat stale or mismatched evidence as context only.
3. Isolate failures with the smallest allowed reproduction. Record observations and distinguish product defects from fixture, dependency and environment failures. Compare with an available baseline when attribution matters, protecting user work. After an authorized fix, repeat the failed check and the relevant regression check.
4. Limit conclusions to demonstrated behavior. A build establishes build health. Smoke tests establish the sampled path. Skipped, blocked or running checks cannot support a pass. If a prerequisite is unavailable, continue feasible source, test and CI review and identify gaps.

Review authorizes in-scope evidence gathering. Destructive actions, migrations, load tests and automatic dependency fixes require explicit authorization and applicable permissions. Use an existing authorized runtime. Start a local server, including through a test runner, only when explicitly requested and permitted. Browser actions with writes or external effects require an authorized test environment, disposable data and sandboxed integrations.

Keep security QA defensive and redact sensitive evidence. Read the [security checklist](references/security-checklist.md) for a requested security pass or a material change to a trust boundary. Distinguish affected installed dependency versions from deployed exposure. Use the dedicated security-review skill for explicit best-practices reviews when available.

For every new file, follow project instructions, tooling and nearby examples for naming and placement. Reuse folders and leave unrelated files in place.

Keep temporary fixtures, logs and raw evidence in a private task folder outside the checkout. Report inline by default. Reuse the project’s existing external report folder and layout across skills. Otherwise route requested HTML reports to the sibling `<project>-reports/qa/YYYY-MM-DD/` with unique names. Keep these artifacts out of commits.

## Report

Lead with confirmed findings in impact order. Include severity, affected behavior, file and line or reproduction, impact and a concrete fix direction. Separate unverified risks with missing checks from improvements supported by observations. Include checks run and material gaps. Use the [report template](references/report-template.md) when useful for strict or release reports.

- **Blocker** — Prevents launch or a critical flow, causes material data loss or exposes a critical production trust boundary.
- **High** — Breaks an important flow or creates a serious security, reliability or accessibility issue with material impact.
- **Medium** — Degrades a non-core flow, creates recoverable friction or leaves a material hardening or operations gap.
- **Low** — Minor defect or improvement with limited impact.

Give a verdict only for a requested readiness decision. Apply the first matching condition.

- **Not ready** — A confirmed failure violates a release requirement.
- **Readiness unverified** — A material check lacks conclusive evidence. Name the missing check.
- **Conditionally ready** — All required gates passed and residual risk requires specific mitigation or owner acceptance. State the condition and whether it has occurred.
- **Ready from checked scope** — Applicable requirements passed. Identify candidate, environment and scope limitations.
