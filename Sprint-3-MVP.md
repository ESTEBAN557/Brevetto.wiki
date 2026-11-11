[← Back to Sprint 3](Sprint-3)

# Sprint 3 MVP

## Purpose

This page documents the MVP functionality implemented and documented for the Sprint 3 user stories related to contract-record retrieval, document access and printing, auditability, and external document submission.

The scope is traced to the following user stories and test cases from the product backlog:

- US-018 — Search Contract Records.
- US-019 — View Document.
- US-020 — Download Document.
- US-021 — Print Document.
- US-022 — Filter Documents by Type.
- US-023 — View Audit History for a Document.
- US-024 — View Audit History for a Contract Record.
- US-025 — Record Document Actions.
- US-026 — Submit Digital Document.
- US-027 — Associate Document with Contract.

The documented Sprint 3 scope contains 45 designed cases: TC-086 to TC-130. The current acceptance-test source contains 41 executable methods for TC-086 to TC-098 and TC-103 to TC-130. The four printing cases, TC-099 to TC-102, are documented in the test design but still require their own executable acceptance methods.

---

## 1. MVP scope

| User story | Name | Epic | Release | Priority | Story points | Assignee |
|---|---|---|---:|---|---:|---|
| US-018 | Search Contract Records | Document Retrieval | 1 | Must | 3 | Juan David Ortiz Moncada |
| US-019 | View Document | Document Retrieval | 1 | Must | 2 | Felipe Giraldo Neira |
| US-020 | Download Document | Document Retrieval | 2 | Must | 2 | Santiago Sanchez Lara |
| US-021 | Print Document | Document Retrieval | 3 | Won't | 3 | — |
| US-022 | Filter Documents by Type | Document Retrieval | 1 | Must | 2 | Isabella Bejarano López |
| US-023 | View Audit History | Audit and Traceability | 1 | Must | 3 | Esteban Alvarez Garcia |
| US-024 | View Record Audit History | Audit and Traceability | 2 | Must | 3 | Juan David Ortiz Moncada |
| US-025 | Record Document Actions | Audit and Traceability | 1 | Must | 3 | Felipe Giraldo Neira |
| US-026 | Submit Digital Document | Web Document Submission | 2 | Must | 3 | Santiago Sanchez Lara |
| US-027 | Associate Document with Contract | Web Document Submission | 2 | Must | 3 | Isabella Bejarano López |

**Total documented scope:** 29 story points across ten stories. US-021 has priority **Won't** in the backlog, so its four acceptance cases are documented but are not included in the current executable acceptance-test file.

---

## 2. Functional capabilities

### 2.1 Contract-record search — US-018

An authenticated user can search contract records using:

- Contract number.
- Client name.
- Client identification number or NIT.
- Property address.

The API returns matching records, supports an empty-result response, and allows the user to open the selected contract and its digital record.

**Relevant endpoints and interface:**

- `GET /api/v1/contracts/?q=<criterion>`.
- `GET /api/v1/contracts/{id}/`.
- `GET /api/v1/contracts/{id}/documents/`.
- Administrative contract search and record pages in the frontend.

### 2.2 Document viewing — US-019

A user can list the documents belonging to a contract record and request a temporary viewing URL for an available document. Viewing does not change the stored file or its metadata. If the object is missing from storage, the API returns a clear `404` response with the `file_unavailable` error and does not create a false consultation event.

**Relevant endpoint:**

- `GET /api/v1/documents/{id}/view-url/`.

The production configuration uses temporary signed URLs with a 15-minute lifetime. The browser interface supports PDF/image preview and a fallback to secure download when required.

### 2.3 Document download — US-020

A user can request a secure download URL for a document. The response preserves the original filename and the original file remains associated with the contract record. Missing objects are reported with `404` and do not create a false download event.

**Relevant endpoint:**

- `GET /api/v1/documents/{id}/download-url/`.

US-020 also includes the contract-record export capability documented in the main repository. The acceptance cases in this page focus on individual document download; the ZIP export has additional coverage in `test_export_zip.py`.

### 2.4 Printing a document — US-021

The user story defines a print action for an available document. The expected behavior is to send the selected document to the browser's printing function, use the document's content for the print output, report an unavailable file clearly, and leave the stored document unchanged.

The current backlog priority is **Won't**, Release 3. The interface implementation is documented in the Sprint 3 product changes, but TC-099–TC-102 still require dedicated executable acceptance methods. They are therefore included in the test design and tracked as pending in the execution page.

### 2.5 Filtering documents by type — US-022

A user can filter the documents in a contract record by document type, remove the filter, and receive a clear empty-result message when no document matches. Filtered documents remain linked to the selected contract record.

**Relevant endpoint:**

- `GET /api/v1/contracts/{id}/documents/?document_type=<code>`.

The frontend provides a document-type selector, a remove-filters action, and an empty-state message.

### 2.6 Document audit history — US-023

The system exposes the audit events associated with a document, including:

- Uploads.
- Metadata modifications.
- Visual consultations.
- The user or system actor.
- Date and time.
- Before-and-after values when metadata changes.

**Relevant endpoint:**

- `GET /api/v1/documents/{id}/audit-trail/`.

### 2.7 Contract-record audit history — US-024

The system aggregates the audit events of the documents within a contract record. Users can identify the affected filing, the actor, the timestamp, the type of action, and the recorded metadata change. A record with no events returns an empty history rather than an error.

**Relevant endpoint:**

- `GET /api/v1/contracts/{id}/audit-trail/`.

### 2.8 Recording document actions — US-025

Document actions are recorded with the information needed for traceability:

- Action type.
- Document and contract association.
- User or system actor.
- Timestamp.
- Client IP address when available.
- Before-and-after metadata values for changes.

The audit log is append-only at the application level and is protected by the PostgreSQL immutability controls described in the project documentation.

### 2.9 External digital submission — US-026

A client can verify a contract and submit a supported document through the public portal without using the internal staff interface. The system validates the file, creates a filing number, returns a receipt with a signature, and queues the received document for subsequent processing.

**Relevant endpoints:**

- `POST /api/v1/portal/verify-contract/`.
- `POST /api/v1/portal/submit-document/`.

Unsupported files are rejected with a validation message and do not create a document record.

### 2.10 Associating a submitted document with a contract — US-027

The public submission flow associates a valid document with the contract identified during portal verification. The receipt confirms the contract number, and the new document becomes available in the corresponding digital record. If the contract cannot be identified, the system reports the error and does not create the document.

---

## 4. Implementation task status

The task lists from the product-backlog stories are consolidated below. “Implemented” means that the corresponding behavior exists in the application or its automated test source. It does not by itself mean that a preserved execution report exists.

| Story | Implementation tasks | Test task |
|---|---|---|
| US-018 | Search by contract number, client, identification, address, and no-result criteria; display and open matching records. | Acceptance methods TC-086–TC-090 implemented; execution evidence pending. |
| US-019 | List record documents, generate view URLs, preserve stored content, and handle unavailable files. | Acceptance methods TC-091–TC-094 implemented; execution evidence pending. |
| US-020 | Generate individual download URLs, preserve original content, and handle unavailable files. | Acceptance methods TC-095–TC-098 implemented; ZIP export has separate tests. |
| US-021 | Provide a print option, generate print output, preserve the original document, and handle unavailable files. | Test design TC-099–TC-102 documented; executable acceptance methods pending. |
| US-022 | Expose document types, apply and remove filters, show empty results, and preserve record associations. | Acceptance methods TC-103–TC-107 implemented; execution evidence pending. |
| US-023 | Retrieve document history, show actor and timestamp, show changes and consultations, and handle empty history. | Acceptance methods TC-108–TC-112 implemented; execution evidence pending. |
| US-024 | Aggregate record events, show actors/timestamps, filter actions, show modifications, and handle empty history. | Acceptance methods TC-113–TC-117 implemented; execution evidence pending. |
| US-025 | Record actions, actor, timestamp, changes, document association, and consultation IP. | Acceptance methods TC-118–TC-122 implemented; execution evidence pending. |
| US-026 | Provide public submission, validate files, store valid files, return confirmation, and queue processing. | Acceptance methods TC-123–TC-126 implemented; execution evidence pending. |
| US-027 | Validate contract identifiers, associate submissions, confirm the contract, and expose the document in the record. | Acceptance methods TC-127–TC-130 implemented; execution evidence pending. |

---

## 5. Definition of done

The Sprint 3 MVP scope is considered functionally complete when:

- Each story has an implemented workflow or API behavior.
- The acceptance cases are traceable to a user story and an automated test method.
- Empty, unavailable, invalid, and unauthorized-flow conditions return explicit outcomes.
- Stored documents are not modified by viewing or downloading.
- Audit events preserve the actor, timestamp, action, and relevant details.
- Public submissions validate the file before persistence.
- Valid submissions are associated with the correct contract and made available for processing.
- The result of the test execution is recorded separately from the test design.

The first seven conditions are represented in the implementation and acceptance-test source file. The execution-result condition requires a preserved pytest output or CI run identifier; the [Test Execution - Sprint 3](Test-Execution-Sprint-3) page records the available evidence and its current limitations.

---

## 6. Implementation evidence

| Area | Repository evidence |
|---|---|
| Contract search and filters | `backend/apps/core/filters.py`, contract API views and `backend/apps/core/tests/` |
| Document view and download | `backend/apps/documents/views.py`, storage services, and document API tests |
| Type filtering | Contract-record API and frontend record filter implementation |
| Document and record audit history | `backend/apps/documents/services/audit.py`, audit API, and audit tests |
| Public submission | Portal API, serializers, throttling/token validation, and portal tests |
| Sprint 3 acceptance traceability | `backend/apps/documents/tests/test_sprint3_acceptance.py` |
| Browser behavior | `e2e/tests/brevetto.spec.ts` |
| Production packaging | `docker-compose.prod.yml`, `deploy/Caddyfile`, and `deploy/README.md` |

---

## 7. Acceptance-test coverage

| Story | Test cases | Coverage summary |
|---|---|---|
| US-018 | TC-086–TC-090 | Contract number, client, address, no results, and record access. |
| US-019 | TC-091–TC-094 | Document listing, temporary view URL, preservation, and unavailable file. |
| US-020 | TC-095–TC-098 | Original filename, stored bytes, unavailable file, and record preservation. |
| US-021 | TC-099–TC-102 | Print option, print output, unavailable file, and preservation of the stored document. Dedicated executable methods are pending. |
| US-022 | TC-103–TC-107 | Type list, active filter, filter removal, empty result, and record association. |
| US-023 | TC-108–TC-112 | Document audit events, actor, timestamp, modifications, consultation, and empty history. |
| US-024 | TC-113–TC-117 | Aggregated record history, actor, timestamp, modifications, filtered consultation, and empty history. |
| US-025 | TC-118–TC-122 | Action recording, actor, timestamp, before/after values, and consultation IP. |
| US-026 | TC-123–TC-126 | Valid submission, invalid file, receipt, and processing queue. |
| US-027 | TC-127–TC-130 | Contract association, unknown contract, receipt confirmation, and record availability. |

---

## 8. MVP conclusion

The implementation covers the central retrieval, traceability, printing, and external-submission workflows required to make the Brevetto MVP useful to staff and clients. It also includes explicit behavior for missing files, invalid submissions, empty searches, and records without audit events.

The MVP documentation now includes ten backlog stories. Nine stories have executable acceptance methods in the current source file, while US-021 has its four acceptance cases designed and tracked for implementation. Public production use remains subject to the deployment, data-protection, usability, and operational conditions documented in [Project Feasibility](Project-Feasibility).

## References

- [Sprint 3](Sprint-3)
- [Test Case Design - Sprint 3](Test-Case-Design-Sprint-3)
- [Test Execution - Sprint 3](Test-Execution-Sprint-3)
- [Project Feasibility](Project-Feasibility)
- `backend/apps/documents/tests/test_sprint3_acceptance.py`
- `CHANGELOG.md`
