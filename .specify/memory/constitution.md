<!--
Sync Impact Report
- Version change: template (unratified) -> 1.0.0
- Modified principles:
	- Template Principle 1 -> I. Maintainable Code Quality
	- Template Principle 2 -> II. Risk-Based Testing Standards
	- Template Principle 3 -> III. Consistent and Accessible User Experience
	- Template Principle 4 -> IV. Measurable Performance
	- Template Principle 5 -> Removed (four principles requested)
- Added sections:
	- Quality and Performance Gates
	- Development Workflow
- Removed sections: None (template placeholders were concretized)
- Templates requiring updates:
	- updated: .specify/templates/plan-template.md
	- updated: .specify/templates/spec-template.md
	- updated: .specify/templates/tasks-template.md
	- updated: .github/agents/speckit.tasks.agent.md
- Follow-up TODOs: None
-->
# Sakrala Constitution

## Core Principles

### I. Maintainable Code Quality
All production code MUST pass the repository's configured formatter, linter, type checker,
and static analysis before merge. Components and modules MUST have one clear responsibility,
use descriptive names, handle expected failures explicitly, and avoid duplication when a shared
abstraction demonstrably reduces complexity. Public behavior and non-obvious design decisions MUST
be documented. Reviewers MUST reject unexplained complexity and unrelated refactoring. These rules
keep a multi-feature planning application understandable and safe to change.

### II. Risk-Based Testing Standards
Every behavior change MUST include automated tests at the lowest effective level. Unit tests MUST
cover business rules and edge cases; integration tests MUST cover persistence, external boundaries,
and contracts; end-to-end tests MUST cover each critical user journey. A regression fix MUST include
a test that fails before the fix. Tests MUST be deterministic, isolated, and runnable in continuous
integration. Changed code MUST NOT reduce the enforced coverage baseline, and all required tests MUST
pass before merge. Testing effort scales with user impact and change risk, never with convenience.

### III. Consistent and Accessible User Experience
User-facing features MUST reuse established navigation, terminology, components, validation,
feedback, and state patterns. Every workflow MUST define loading, empty, error, success, and
permission-denied states where applicable. Interfaces MUST support keyboard operation, visible
focus, semantic labels, and WCAG 2.2 AA contrast. Responsive behavior MUST be verified at supported
mobile and desktop sizes. A deliberate exception MUST be documented in the feature plan and
approved during review. Consistency reduces errors for couples and collaborators managing sensitive,
time-bound wedding information.

### IV. Measurable Performance
Every feature plan MUST define measurable budgets for its critical user journeys, including response
time, rendering responsiveness, and data volume or concurrency where relevant. Unless a stricter
feature budget is approved, interactive actions MUST acknowledge input within 100 ms, primary pages
MUST render usable content within 2.5 seconds at the defined reference conditions, and API requests
MUST complete within 500 ms at p95 excluding documented third-party latency. Performance tests MUST
exercise representative data, and a change that exceeds a budget MUST be optimized or accompanied by
an approved exception with evidence and a remediation plan.

## Quality and Performance Gates

- Specifications MUST include independently testable acceptance scenarios, accessibility needs,
	critical user journeys, representative data scale, and measurable performance outcomes.
- Plans MUST state the quality tools, test strategy, supported viewports and assistive interactions,
	reference environment, and performance budgets used to verify the feature.
- Tasks MUST include tests before implementation where practical, UX-state and accessibility checks,
	and performance verification for every affected critical journey.
- Continuous integration MUST run applicable formatting, linting, static analysis, automated tests,
	and performance checks. A required gate MAY be waived only through the governance exception process.

## Development Workflow

1. Define prioritized, independently testable user journeys and measurable success criteria.
2. Record technical decisions and pass the Constitution Check before implementation begins.
3. Add or update tests, confirm regression tests expose the defect when applicable, then implement.
4. Review code quality, test evidence, UX consistency, accessibility, and performance against the plan.
5. Merge only after required automated checks pass and all approved exceptions are documented.

Pull requests MUST link the governing specification and include verification evidence. Reviewers MUST
confirm that the delivered behavior matches acceptance scenarios and that no unrelated scope was
introduced.

## Governance

This constitution supersedes conflicting project practices and templates. Amendments require a
documented proposal describing the change, rationale, migration impact, and affected artifacts;
approval by the project maintainers; and synchronized updates to dependent templates and guidance.

Versions follow semantic versioning: MAJOR for incompatible governance changes or removed/redefined
principles, MINOR for new principles or materially expanded obligations, and PATCH for clarifications
that do not change obligations. Every amendment MUST update the Sync Impact Report and Last Amended
date.

Every specification, implementation plan, task list, and pull request MUST be reviewed for compliance.
Complexity or a gate exception MUST identify its owner, evidence, expiration or remediation date, and
approver. Reviewers MUST block unapproved violations. Governance compliance is reassessed at each
release and whenever a principle changes.

**Version**: 1.0.0 | **Ratified**: 2026-08-11 | **Last Amended**: 2026-08-11
