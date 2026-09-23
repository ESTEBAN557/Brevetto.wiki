[← Back to Sprint 1](Sprint-1)

# Branching Strategy

## Purpose

This page defines the branching strategy used by the Brevetto project.

The objective is to maintain a simple and predictable Git workflow that supports frequent integration during MVP development while keeping the `main` branch stable and integrable.

The project adopts **GitHub Flow** because the current development process requires short-lived branches and frequent integration rather than long-lived development branches.

## Adopted Strategy

Brevetto uses **GitHub Flow** as its branching strategy.

The strategy is based on a stable `main` branch and short-lived branches created for specific development tasks.

For the MVP, an increment can use one branch for the implementation and tests
of a user story and a separate `docs/` branch for its execution evidence when
that evidence is maintained as an independent deliverable.

The following branch types are used:

| Branch | Purpose | Example | 
 | ----- | ----- | ----- | 
| `main` | Stable and always integrable branch | `main` | 
| `feature/<id>-<description>` | New functionality associated with a backlog item | `feature/US-004-create-document-record` | 
| `fix/<id>-<description>` | Defect correction  | `fix/BUG-012-document-upload` | 
| `docs/<id>-<description>` | Documentation-only changes | `docs/US-005-capture-document-metadata` | 
| `chore/<id>-<description>` | Maintenance, tooling, or configuration | `chore/CI-001-add-ruff` | 

Branch names should be short, descriptive, and associated with the work being performed using the project's issue/story IDs (e.g., `US-004`, `US-005`, `US-007`, `US-010`, `US-011`, `US-013`, `US-015`).

## Branch Responsibilities

### `main`

The `main` branch represents the stable integration branch.

The following rules apply:

* It must remain integrable.

* Direct pushes are not allowed.

* Changes must be integrated through a Pull Request.

* Required CI checks must pass before merging.

* Required reviews must be completed before merging.

### Feature Branches

Feature branches are used to implement new functionality from the product backlog.

Naming convention:

```
feature/<id>-<description>

```

Examples based on Brevetto backlog items:

```
feature/US-004-create-document-record
feature/US-005-capture-document-metadata
feature/US-007-update-document-metadata
feature/US-010-extract-text-from-document
feature/US-011-process-multiple-documents
feature/US-013-identify-related-contract
feature/US-015-validate-document-classification

```

### Fix Branches

Fix branches are used to correct defects or unexpected behavior.

Naming convention:

```
fix/<id>-<description>

```

Example:

```
fix/BUG-012-document-upload

```

### Documentation Branches

Documentation branches are used for changes that affect only project documentation.

Naming convention:

```
docs/<id>-<description>

```

Example:

```
docs/US-005-capture-document-metadata

```

Test execution reports are documentation deliverables and may use the same
branch type. Store them under `docs/test-results/` and associate them with the
user story being reported.

Example:

```
docs/US-001-test-execution-report
docs/test-results/US-001_TEST_EXECUTION-REPORT.md
```

### Chore Branches

Chore branches are used for maintenance, tooling, configuration, or other changes that do not represent a new product feature.

Naming convention:

```
chore/<id>-<description>

```

Example:

```
chore/CI-001-add-ruff

```

## Development Workflow

The standard workflow for a development task is:

1. Update the local `main` branch before starting the task.

2. Create a short-lived branch associated with a backlog item (e.g., `feature/US-004-create-document-record`) or identified maintenance task.

3. Implement the change using small commits with a single clear intention.

4. Open a Pull Request from the working branch into `main`.

5. Wait for CI to complete successfully and request the required review.

6. Resolve review observations and update the same branch when necessary.

7. Merge the Pull Request into `main`.

8. Delete the working branch after the Pull Request has been merged.

Direct pushes to `main` are strictly prohibited.

After a Pull Request is merged, delete both the remote branch and the local
tracking branch unless the branch is intentionally retained for active work.
The merged commit remains available through `main` and the Pull Request.

## Branch Lifecycle

Branches should have a short lifecycle.

The expected lifecycle is:

```
main
  |
  +--> create short-lived branch (e.g., feature/US-010-extract-text-from-document)
          |
          +--> implement changes
          |
          +--> run validation
          |
          +--> open Pull Request
          |
          +--> CI + review
          |
          +--> merge into main
          |
          +--> delete branch

```

Branches should not remain open longer than necessary because the strategy is intended to support small, frequent integrations.

## Applied Project Sequence

The initial Brevetto setup followed this sequence:

| Order | Branch | Commit | Purpose | Result |
|-------|--------|--------|---------|--------|
| 1 | `chore/ARCH-001-bootstrap-project-architecture` | `chore: bootstrap project architecture (ARCH-001)` | Establish the executable repository structure and service configuration | Merged into `main` |
| 2 | `docs/ARCH-002-project-documentation` | `docs: add project documentation and roadmap (ARCH-002)` | Add the README, changelog, and project documentation | Merged into `main` |
| 3 | `feature/US-001-generate-registration-number` | `feat: generate unique registration numbers (US-001)` | Implement US-001 and its automated tests | Merged into `main` |
| 4 | `docs/US-001-test-execution-report` | `docs: add US-001 test execution evidence` | Publish the test cases and execution evidence | Merged into `main` |

This sequence is consistent with GitHub Flow: every change was made on a
short-lived branch, integrated through a Pull Request, and merged into
`main`. Documentation and test evidence were intentionally separated from the
feature implementation because they have different review purposes.

After the final Pull Request in an increment is merged, clean up the merged
branches:

```powershell
git switch main
git pull --ff-only origin main
git branch -d docs/US-001-test-execution-report
git push origin --delete docs/US-001-test-execution-report
git fetch --prune
```

Apply the same cleanup to the merged feature, documentation, and chore
branches. Use `git branch -D` only after confirming that the branch commits
already exist in `origin/main`.

## Commit Strategy

Commits should be small, focused, and related to a single intention.

Commit messages should be clear and written in the imperative mood, following the **Conventional Commits** specification.

Examples aligned with Brevetto backlog items:

```
feat: add document record creation logic (US-004)
feat: add document metadata capture fields (US-005)
feat: implement text extraction from PDF documents (US-010)
feat: implement batch processing for multiple documents (US-011)
fix: correct filing number generation algorithm
docs: document classification validation requirements (US-015)
test: add unit tests for related contract identification (US-013)
chore: update Ruff linting configuration

```

The following practices should be avoided:

* Mixing unrelated features in the same commit.

* Combining unrelated refactoring with a feature.

* Combining broad formatting changes with functional changes.

* Using unclear commit messages that do not describe the purpose of the change.

## Pull Request Rules

Every Pull Request should include the following information:

* Reference to the corresponding backlog item (e.g., `US-004`, `US-010`, `US-015`).

* Description of the behavior added or corrected.

* Evidence of tests or validations performed.

* Identification of migrations and configuration changes.

* Impact on the API, database, storage, or worker.

* Security notes when the change handles files, credentials, permissions, or other security-sensitive functionality.

Pull Requests should provide enough context for reviewers to understand the scope and potential impact of the change.

## Pull Request Validation

A Pull Request must not be merged when any of the following conditions applies:

* Required CI checks have failed.

* There are unresolved merge conflicts.

* A required review has not been completed.

* Required validation evidence is missing.

* Required changes identified during review have not been addressed.

Once the required checks and reviews are complete, the Pull Request can be merged into `main`.

## Integration Rules

All changes must be integrated into `main` through a Pull Request.

The integration process should ensure that:

```
Working Branch
      |
      v
Pull Request
      |
      +--> CI validation
      |
      +--> Code review
      |
      v
    main

```

After successful integration, the short-lived branch should be deleted. This keeps the repository focused on active work and avoids accumulating stale branches.

## Branch Naming Summary

| Type | Naming Pattern | Use | 
 | ----- | ----- | ----- | 
| Main | `main` | Stable integration branch | 
| Feature | `feature/<id>-<description>` | New backlog functionality (e.g., `feature/US-004-create-document-record`) | 
| Fix | `fix/<id>-<description>` | Defect correction (e.g., `fix/BUG-012-document-upload`) | 
| Documentation | `docs/<id>-<description>` | Documentation changes (e.g., `docs/US-005-capture-document-metadata`) | 
| Chore | `chore/<id>-<description>` | Maintenance, tooling, or configuration (e.g., `chore/CI-001-add-ruff`) | 

## Commit Type Summary

| Type | Purpose | Example | 
 | ----- | ----- | ----- | 
| `feat` | New functionality | `feat: add text extraction logic (US-010)` | 
| `fix` | Defect correction | `fix: resolve file upload buffer overflow` | 
| `docs` | Documentation changes | `docs: update classification validation flow (US-015)` | 
| `test` | Test-related changes | `test: cover multiple document processing (US-011)` | 
| `chore` | Maintenance or tooling | `chore: update linting rules` | 

## References

The branching strategy is based on official standards and specifications:

* [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow?utm_source=gemini) – Official GitHub documentation describing the GitHub Flow workflow based on branches, Pull Requests, review, and integration.

* [Conventional Commits](https://www.conventionalcommits.org/?utm_source=gemini) – Specification for a structured commit message convention based on a type, optional scope, and description.

The branch prefixes, Pull Request requirements, validation criteria, and repository-specific rules defined in this document are project conventions adopted by Brevetto.