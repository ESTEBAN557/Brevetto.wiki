[← Back to Sprint 1](Sprint-1)

# Naming Standards

## Purpose

This page defines the naming standards used throughout the Brevetto project.

The objective is to maintain clear, predictable, and consistent naming across the different technologies that compose the system. The project uses different programming languages and frameworks, so the naming standards follow the idiomatic conventions of each technology instead of enforcing a single convention across the entire codebase.

These standards apply to source code, APIs, infrastructure, documentation, and other project artifacts where naming consistency is relevant.

---

## Naming Principles

The following principles apply across the project:

- The official language for source code identifiers is English.
- Names must clearly express their purpose and domain meaning.
- Different languages must not be mixed within the same identifier.
- Ambiguous abbreviations should be avoided.
- Generic names such as `data` or `temp` should be avoided when a more meaningful name can be used.
- Single-letter names should only be used for very local contexts, such as simple loop indexes.
- Comments should explain decisions, constraints, or risks rather than repeat what the code already expresses.
- Public API names, events, and data contracts must remain stable once they are consumed by another application.
- Acronyms should normally be written as words, following the naming conventions of the corresponding language or framework.

### Domain Naming

Domain concepts must use consistent English terminology throughout the codebase.

For example:

```text
Document
CaseFile
DocumentType
filingNumber