# QA Report Template

Use this shape for strict QA or release-readiness reports. Keep it concise; omit sections that do not apply.

## Release Status (readiness requests only)

Use `Not ready`, `Readiness unverified`, `Conditionally ready`, or `Ready from checked scope` as defined in [the main skill](../SKILL.md).

Name the candidate and environment. Explain the decision with the strongest evidence or the material check that is still missing.

## Findings

List confirmed issues first, ordered by severity.

```text
[Severity] Title
Evidence — command, screenshot, console/network error, or file and line.
Impact — user, security, operational, or deployment consequence.
Reproduction — exact permitted command or steps.
Fix direction — concrete next action.
```

## Risks And Unknowns

List important areas that could not be verified. State what evidence is missing, such as no staging credentials, no production env values, no test account, unavailable browser, missing deployment target, or audit command unavailable.

## Improvements

List suggestions that are not confirmed defects.

```text
[Priority] Title
Evidence — observed code, behavior, or check result.
Benefit — why this reduces risk or improves quality.
Suggested change — concrete implementation direction.
```

## Checks Run

- Command or manual check: pass/fail and short result.
- Browser flow: viewport, route, pass/fail, evidence path if any.

## Checks Not Run

- Check name: reason it was skipped.

## Release Gate (readiness requests only)

State the smallest specific condition required to move forward, such as fixing blockers, accepting a documented risk, adding env values, verifying staging auth, or rerunning a failed build.
