# Contributing to Sakrala

Thank you for contributing. Sakrala uses Spec Kit to keep requirements, technical decisions, tests,
and implementation work traceable. Contributors are expected to update the relevant specification
artifacts before changing application code.

## Table of Contents

- [Prerequisites](#prerequisites)
- [New to Spec Kit?](#new-to-spec-kit)
- [Install Spec Kit and Choose an AI Tool](#install-spec-kit-and-choose-an-ai-tool)
  - [Install the Specify CLI](#install-the-specify-cli)
  - [First-Time Setup After Cloning: Antigravity](#first-time-setup-after-cloning-antigravity)
  - [Other Supported AI Tools](#other-supported-ai-tools)
- [Check the Current Version and Phase](#check-the-current-version-and-phase)
- [Governing Rules](#governing-rules)
- [Spec Kit Workflow](#spec-kit-workflow)
  - [1. Specify the Change](#1-specify-the-change)
  - [2. Clarify Material Ambiguities](#2-clarify-material-ambiguities)
  - [3. Create and Review the Plan](#3-create-and-review-the-plan)
  - [4. Generate and Analyze Tasks](#4-generate-and-analyze-tasks)
  - [5. Implement and Converge](#5-implement-and-converge)
- [Working with Feature Context](#working-with-feature-context)
- [Quality and Testing](#quality-and-testing)
- [Pull Requests](#pull-requests)
- [Documentation Changes](#documentation-changes)

## Prerequisites

- Git and a Bash-compatible shell. The repository's Spec Kit scripts are configured for `sh`.
- Python 3.11 or newer and `uv` (recommended) or `pipx` to install the Specify CLI.
- A supported AI coding agent. This checkout currently installs GitHub Copilot command files, but
  contributors may use another supported integration after configuring it as described below.
- A local checkout where commands can run from the repository root.

The installed Spec Kit version is recorded in `.specify/init-options.json`. Do not manually edit
generated integration manifests under `.specify/integrations/`.

## New to Spec Kit?

Read the official [Spec Kit README](https://github.com/github/spec-kit) before contributing. It
explains spec-driven development, installation, supported AI coding agents, commands, and the core
workflow. These official references provide additional detail:

- [Installation guide](https://github.com/github/spec-kit/blob/main/docs/installation.md)
- [Quick start](https://github.github.io/spec-kit/quickstart.html)
- [Supported AI integrations](https://github.github.io/spec-kit/reference/integrations.html)
- [Complete methodology](https://github.com/github/spec-kit/blob/main/spec-driven.md)
- [Upgrade guide](https://github.com/github/spec-kit/blob/main/docs/upgrade.md)

Use the official documentation as the authority for CLI installation and agent-specific behavior;
this guide describes the conventions required by this repository.

## Install Spec Kit and Choose an AI Tool

Use this section for first-time Spec Kit installation and for configuring another AI coding agent
after cloning Sakrala.

| Setup item | Sakrala default | Antigravity contributor | Contributor action |
|---|---|---|---|
| Integration key | `copilot` | `agy` | Confirm with `specify integration list` |
| Integration layout | Commands in `.github/agents/` and `.github/prompts/` | Skills-based IDE integration | Let Spec Kit install Antigravity skills automatically |
| Command form | `/speckit.*` | Use the form exposed by installed Antigravity skills | Check the official integration reference if commands are not visible |
| Default integration | `copilot` | Keep `copilot` by default | Do not run `specify integration use agy` without maintainer approval |
| Shared artifacts | Constitution, specs, plans, tasks, and workflows | The same shared artifacts | Read them before changing code |
| Generated agent files | Committed for team support | Local unless maintainers approve team support | Review `git status` and exclude personal setup files from feature PRs |

### Install the Specify CLI

Install the Specify CLI with `uv` using a released version from the official
[release list](https://github.com/github/spec-kit/releases). Keep the leading `v` in the tag:

```bash
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git@vX.Y.Z
specify version
```

Alternatively, install the published package or use a supported `pipx` method from the official
installation guide:

```bash
uv tool install specify-cli
specify version
```

List the AI coding-agent integrations supported by the installed CLI:

```bash
specify integration list
```

This repository currently has only the `copilot` integration installed, as recorded in
`.specify/integration.json`. The bundled workflow also declares compatibility with `claude`,
`gemini`, and `opencode`; compatibility in the workflow does not mean their command files are already
installed in this checkout.

### First-Time Setup After Cloning: Antigravity

If you use Antigravity and are new to Spec Kit, complete the CLI installation above and then follow
these steps:

1. Read the official Spec Kit README and Quick Start linked above. In this project, specifications
  and plans are source artifacts; do not begin by asking the agent to write application code directly.
2. Install and sign in to Antigravity according to its vendor documentation.
3. From the Sakrala repository root, confirm that Spec Kit recognizes Antigravity and inspect the
  current project integration state:

  ```bash
  specify integration list
  specify integration info agy
  specify integration status
  ```

4. Install Antigravity as an additional project integration:

  ```bash
  specify integration install agy --script sh
  ```

  Antigravity is skills-based, so Spec Kit installs its skills automatically. Installation does not
  change the default integration. Do not use `--force` if the CLI reports a conflict; ask a maintainer.
5. Keep Copilot as the repository default unless maintainers approve a project-wide change. You do
  not need `specify integration use agy` merely to use Antigravity locally.
6. Resolve the active feature and read its artifacts before making changes:

  ```bash
  .specify/scripts/bash/check-prerequisites.sh --json --paths-only
  ```

  Start with `specs/001-wedding-planner/spec.md`, its requirements checklist, and
  `.specify/memory/constitution.md`. Then follow the Spec Kit workflow later in this guide using the
  command form exposed by Antigravity.
7. Review `git status`. Antigravity-generated files remain local unless maintainers decide to commit
  that integration for team support. Do not include personal integration files in an unrelated PR.

### Other Supported AI Tools

If you use another supported AI coding agent:

1. Install and authenticate that agent according to its vendor documentation.
2. Confirm the integration name and usage notes in the official supported-integrations guide.
3. From a clean working tree, inspect integration status and install the agent integration into this
  existing project:

  ```bash
  specify integration status
  specify integration install <agent> --script sh
  ```

4. To make an installed integration the project default, activate it explicitly:

  ```bash
  specify integration use <agent>
  ```

5. Review every generated or modified file before continuing. Do not overwrite project-local
  constitution, template, workflow, or feature changes.
6. Commit integration files only when the project intentionally adds team-wide support for that
  agent. Personal editor configuration should remain local.

For a new project, use `specify init <project> --integration <agent>` instead. Do not rerun `init` as
the routine method for adding an integration to this already initialized repository. Some integration
combinations are not declared safe for simultaneous installation; follow the CLI guidance and do not
use `--force` without maintainer approval.

Command invocation differs by integration. Most agents use `/speckit.*` slash commands; skills-mode
integrations may use `$speckit-*`; GitHub Copilot CLI may require selecting an agent or addressing it
in a prompt. Follow the official integration guide for the exact syntax, then use the same repository
workflow and artifacts described below.

Do not upgrade Spec Kit or regenerate integrations as part of an unrelated feature pull request.
Tooling upgrades can change managed scripts, templates, and agent files, so submit them separately
with reviewed diffs and updated contributor guidance when needed.

## Check the Current Version and Phase

"Current Spec Kit" can refer to three different values:

- **Installed Spec Kit version**: read `speckit_version` in `.specify/init-options.json`.
- **Workflow definition version**: read `workflow.version` in
  `.specify/workflows/speckit/workflow.yml`.
- **Current feature phase**: infer it from the active feature directory and its artifacts as described
  below. Spec Kit does not store a single phase label.

First resolve the active feature:

```bash
.specify/scripts/bash/check-prerequisites.sh --json --paths-only
```

Read `FEATURE_DIR` from the output, then inspect that directory. Use the first matching state from the
bottom of this table, because later phases retain artifacts from earlier phases:

| Active feature state | Current phase | Next action |
|---|---|---|
| No `spec.md` | Not specified | Run `/speckit.specify` |
| `spec.md` exists and contains unresolved clarification markers or incomplete requirements checklist items | Clarification | Run `/speckit.clarify` |
| `spec.md` is ready and `plan.md` is absent | Specification review | Review the spec, then run `/speckit.plan` |
| `plan.md` exists but design artifacts or Constitution Check are incomplete | Planning | Complete `/speckit.plan` and review the plan |
| Approved `plan.md` exists and `tasks.md` is absent | Task generation | Run `/speckit.tasks`, then `/speckit.analyze` |
| `tasks.md` contains incomplete tasks and implementation has not started | Ready to implement | Resolve analysis findings, then run `/speckit.implement` |
| `tasks.md` contains both completed and incomplete implementation tasks | Implementing | Continue `/speckit.implement` |
| All planned tasks are complete but convergence has not passed | Convergence | Run `/speckit.converge` |
| Convergence reports no remaining work and all checks pass | Review | Open or complete the pull request review |

Useful checks include:

```bash
# Show active feature paths.
.specify/scripts/bash/check-prerequisites.sh --json --paths-only

# List the active feature artifacts after substituting FEATURE_DIR from above.
find specs/001-wedding-planner -maxdepth 2 -type f -print

# Show incomplete and completed implementation tasks when tasks.md exists.
grep -E '^- \[[ xX]\] T[0-9]{3}' specs/001-wedding-planner/tasks.md
```

Do not use the Git branch name alone to determine phase. Feature directories and branch names are
independent, and `.specify/feature.json` or `SPECIFY_FEATURE_DIRECTORY` controls the active feature.

## Governing Rules

Read `.specify/memory/constitution.md` before starting. It defines non-negotiable requirements for:

- maintainable code and automated quality checks;
- risk-based automated testing;
- consistent, accessible user experiences; and
- measurable performance budgets.

When a feature document conflicts with the constitution, the constitution takes precedence. Propose
constitution changes separately through `/speckit.constitution`; do not weaken a principle inside a
feature plan.

## Spec Kit Workflow

The normal contribution flow is:

```text
constitution -> specify -> clarify -> plan -> tasks -> analyze -> implement -> converge -> review
```

The core automated workflow is defined in `.specify/workflows/speckit/workflow.yml`. It runs
`specify`, `plan`, `tasks`, and `implement` with review gates after specification and planning. The
additional commands below are expected for contributor review and risk reduction.

### 1. Specify the Change

For a new feature or behavior change, describe user needs and business outcomes:

```text
/speckit.specify Describe the feature, affected users, constraints, and desired outcomes
```

This creates `specs/<feature-id>/spec.md`, a requirements checklist, and `.specify/feature.json` for
the active feature. Review the generated specification before proceeding. It must have independently
testable user stories, bounded scope, edge cases, accessibility expectations, and measurable success
criteria without prescribing implementation details.

For a small defect, the specification may be concise, but it must still define the failing behavior,
expected behavior, and a regression scenario.

### 2. Clarify Material Ambiguities

Run clarification before technical planning when scope, permissions, data rules, failure behavior, or
acceptance criteria could be interpreted in materially different ways:

```text
/speckit.clarify
```

Resolve critical questions in the specification. Do not defer product decisions into implementation
tasks when they affect user behavior or acceptance tests.

### 3. Create and Review the Plan

Generate the technical plan and design artifacts:

```text
/speckit.plan
```

Review `plan.md`, `research.md`, `data-model.md`, `contracts/`, and `quickstart.md` when present. The
plan must pass its Constitution Check and identify quality tools, automated test levels, accessibility
verification, representative data, a reference environment, and measurable performance budgets.

### 4. Generate and Analyze Tasks

Create an executable task breakdown, then check artifact consistency:

```text
/speckit.tasks
/speckit.analyze
```

Every behavior change requires risk-appropriate automated test tasks. Tasks must be traceable to a
user story or requirement, use concrete file paths, preserve user-story delivery order, and include
UX, accessibility, and performance verification where relevant. Resolve critical analysis findings
before implementation.

### 5. Implement and Converge

Implement the approved tasks:

```text
/speckit.implement
```

The implementation workflow follows tests before production behavior, validates each phase, and marks
completed tasks in `tasks.md`. After implementation, assess the current code against all approved
artifacts:

```text
/speckit.converge
```

If convergence appends tasks, run `/speckit.implement` again and repeat convergence until no specified
work remains.

## Working with Feature Context

Spec Kit resolves the active feature from `.specify/feature.json`. Before running commands on an
existing feature, confirm it points to the intended directory:

```json
{
  "feature_directory": "specs/001-wedding-planner"
}
```

For temporary local selection, set `SPECIFY_FEATURE_DIRECTORY` to the feature directory. Do not commit
an active-feature pointer that unintentionally redirects other contributors to unrelated work.

You can verify feature resolution from the repository root:

```bash
.specify/scripts/bash/check-prerequisites.sh --json --paths-only
```

## Quality and Testing

Before opening a pull request:

1. Run the repository's configured formatter, linter, type checker, and static analysis.
2. Run all automated tests affected by the change, including regression tests for defects.
3. Run integration or contract tests for changed boundaries.
4. Run end-to-end tests for affected critical user journeys.
5. Verify keyboard use, focus visibility, labels, contrast, required UI states, and supported viewports
   for user-facing changes.
6. Measure affected critical journeys against the performance budgets and reference conditions in
   the feature plan.
7. Run the feature's `quickstart.md` validation when present.

Do not lower quality thresholds or skip a required gate to make a change pass. Any exception must
follow the constitution and name its evidence, owner, approver, and remediation date.

## Pull Requests

Keep each pull request focused on one feature, defect, or coherent task group. Include:

- a link to the feature specification and relevant task IDs;
- a concise summary of user-visible and technical changes;
- commands run and their results;
- screenshots or recordings for visible UI changes at relevant mobile and desktop sizes;
- accessibility and performance evidence when affected;
- migrations, compatibility impact, and rollback notes when applicable; and
- any approved constitutional exception.

Reviewers must verify specification alignment, Constitution Check compliance, test evidence, UX
consistency, accessibility, performance budgets, and absence of unrelated changes. Do not merge while
required checks fail or critical `/speckit.analyze` findings remain unresolved.

## Documentation Changes

Update the governing artifact when behavior changes:

- user needs, acceptance behavior, or scope: `spec.md`;
- architecture, dependencies, performance budgets, or test strategy: `plan.md` and design artifacts;
- implementation sequencing or file ownership: `tasks.md`;
- project-wide mandatory rules: the constitution through `/speckit.constitution`;
- contributor workflow: this guide and the root README when discoverability changes.

Generated templates and agent files under `.specify/templates/` and `.github/agents/` affect future
features. Change them only when intentionally updating project-wide workflow behavior, and keep their
instructions synchronized with the constitution.