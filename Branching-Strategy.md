[← Back to Sprint 1](Sprint-1)

# Branching Strategy

## Purpose

This page defines the branching strategy used by the Brevetto project.

The objective is to maintain a simple and predictable Git workflow that supports
frequent integration during MVP development while keeping the `main` branch
stable and integrable.

The project adopts **GitHub Flow** because the current development process
requires short-lived branches and frequent integration rather than long-lived
development branches.

---

## Adopted Strategy

Brevetto uses **GitHub Flow** as its branching strategy.

The strategy is based on a stable `main` branch and short-lived branches created
for specific development tasks.

The following branch types are used:

| Branch | Purpose | Example |
|---|---|---|
| `main` | Stable and always integrable branch | `main` |
| `feature/<id>-<description>` | New functionality associated with a backlog item | `feature/US-027-associate-document` |
| `fix/<id>-<description>` | Defect correction | `fix/BUG-012-document-upload` |
| `docs/<id>-<description>` | Documentation-only changes | `docs/US-015-update-glossary` |
| `chore/<id>-<description>` | Maintenance, tooling, or configuration | `chore/CI-001-add-ruff` |

Branch names should be short, descriptive, and associated with the work being
performed.

---

## Branch Responsibilities

### `main`

The `main` branch represents the stable integration branch.

The following rules apply:

- It must remain integrable.
- Direct pushes are not allowed.
- Changes must be integrated through a Pull Request.
- Required CI checks must pass before merging.
- Required reviews must be completed before merging.

### Feature Branches

Feature branches are used to implement new functionality from the product
backlog.

Naming convention:

```text
feature/<id>-<description>
```

Example :

```text
feature/US-027-associate-document
```

### Fix Branches

Fix branches are used to correct defects or unexpected behavior.

Naming convention:


```text
fix/<id>-<description>
```

Example:


```text
fix/BUG-012-document-upload
```

### Documentation Branches

Documentation branches are used for changes that affect only project
documentation.

Naming convention:

```text
docs/<id>-<description>
```

Example:

```text
docs/US-015-update-glossary
```

### Chore Branches

Chore branches are used for maintenance, tooling, configuration, or other
changes that do not represent a new product feature.

Naming convention:

```text
chore/<id>-<description>
```

Example:

```text
chore/CI-001-add-ruff
```

