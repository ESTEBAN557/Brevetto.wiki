# 4.1 MVP Scope

## Technical Feasibility Note (Sprint 0)
> [!WARNING]
> **Human-in-the-loop Approach**: Automating classification with "zero manual intervention" in a first iteration presents a high risk of misclassification and data loss. The initial scope has been adjusted to include **mandatory post-extraction human validation** (*Human-in-the-loop*) to ensure the integrity of document files and records.

## MVP Functional Scope
The MVP to be developed in the initial sprints will focus on core infrastructure and resolving the critical document management workflow:
- **Clients and Contracts CRUD**: Management of contract owners and their core data structure.
- **Document Upload and Filing Generation**: Automatic and immutable assignment of a unique filing tracking number (*Radicado*).
- **AI Classification Assistant**: AI will analyze the document (OCR + multimodal analysis) and suggest the *DocumentType* and the associated *Contract/Record*. Requires **prior approval from a human operator** via a single-click confirmation.
- **External Web Portal**: Independent web filing portal for external users and clients.
