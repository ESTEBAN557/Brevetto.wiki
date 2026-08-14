[← Back to Sprint 0](Sprint-0)

# MVP Scope

## Technical Feasibility Note — Sprint 0

> [!WARNING]
> **Human-in-the-loop Approach:** Automating document classification with zero manual intervention in the first iteration presents a high risk of misclassification and incorrect document association. The initial scope therefore includes **mandatory human validation after automatic classification** to ensure the integrity of electronic records and document associations.

---

## MVP Functional Scope

The MVP to be developed during the initial sprints will focus on the core capabilities required to address the critical document management workflow.

### 1. Clients and Contracts Management

The MVP shall provide basic management capabilities for clients and contracts, including the creation, consultation, modification, and management of their core information.

This functionality provides the data structure required to associate documents with the corresponding client and contract.

### 2. Document Registration and Filing

The MVP shall allow documents to be registered and incorporated into the document management process.

Each received document shall receive a unique registration number that allows the document to be identified and traced throughout its lifecycle.

### 3. AI-Assisted Document Classification

The MVP shall use AI-assisted document analysis to extract relevant information and suggest:

- The document type.
- The associated client or contract.

The classification process may use OCR and document analysis capabilities.

The classification result shall include a **Classification Confidence Score**.

An authorized Coltebienes administrative user shall review the classification result before the document is definitively associated with the corresponding electronic record.

When the classification is not sufficiently reliable, the user shall perform **Minimal Validation** or manually assign the document to the appropriate contract.

### 4. External Web Portal

The MVP shall provide an independent web portal through which external users can submit documents associated with their contracts.

The portal shall support the submission of required documentation without requiring external users to access the internal administrative interface.

---

## MVP Scope Summary

The initial MVP focuses on four core capabilities:

| Capability | MVP Objective |
|---|---|
| Clients and Contracts Management | Provide the core information required to manage contracts and their associated clients |
| Document Registration and Filing | Register documents and generate a unique registration number |
| AI-Assisted Document Classification | Automatically analyze documents and suggest their type and associated contract, with human validation |
| External Web Portal | Allow external users to submit documents remotely |

The MVP prioritizes the automation of document processing while maintaining human control over classification and document association.