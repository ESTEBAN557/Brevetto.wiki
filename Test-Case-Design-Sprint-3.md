[← Back to Sprint 3](Sprint-3)

# Test Case Design - Sprint 3

## Purpose

This page documents the design and traceability of the Sprint 3 acceptance tests for the contract-record retrieval, document access and printing, auditability, and external document-submission stories.

The acceptance tests are implemented in:

```text
backend/apps/documents/tests/test_sprint3_acceptance.py
```

The file contains **41 executable test methods**. The complete documented design contains **45 test cases**: TC-086–TC-130, including the four printing cases TC-099–TC-102 for US-021. The current source file has no dedicated executable methods for those four printing cases, so the execution page marks them as pending rather than passed.

The execution result is reported separately in [Test Execution - Sprint 3](Test-Execution-Sprint-3).

---

## 1. Scope and traceability

| User story | Name | Acceptance-test identifiers | Number of cases |
|---|---|---|---:|
| US-018 | Search Contract Records | TC-086–TC-090 | 5 |
| US-019 | View Document | TC-091–TC-094 | 4 |
| US-020 | Download Document | TC-095–TC-098 | 4 |
| US-021 | Print Document | TC-099–TC-102 | 4, designed and pending executable methods |
| US-022 | Filter Documents by Type | TC-103–TC-107 | 5 |
| US-023 | View Audit History | TC-108–TC-112 | 5 |
| US-024 | View Record Audit History | TC-113–TC-117 | 5 |
| US-025 | Record Document Actions | TC-118–TC-122 | 5 |
| US-026 | Submit Digital Document | TC-123–TC-126 | 4 |
| US-027 | Associate Document with Contract | TC-127–TC-130 | 4 |
| **Total** | | **TC-086–TC-130** | **45 designed / 41 executable** |

---

## 2. Test strategy

The cases use API and service-level tests with Django and pytest. They verify both the successful workflow and the relevant alternative flows:

- A valid search or document request returns the expected record.
- A missing search result returns an empty collection and a UI-compatible state.
- A stored document can be viewed or downloaded without changing its source record.
- A missing object returns `404` and does not create a false audit event.
- A document-type filter preserves the contract-record association.
- Audit events retain actor, timestamp, action, IP address, and before/after values when applicable.
- A valid public submission creates a filing number and queues processing.
- Invalid files and unknown contracts do not create inconsistent records.

The tests mock asynchronous Celery dispatch and use isolated test storage. External Gemini calls are not part of these acceptance cases.

---

## 3. Preconditions and test data

- PostgreSQL is available through the project test configuration.
- Django test settings and pytest-django are configured.
- The test fixtures create clients, contracts, digital records, users, document types, and sample PDF files.
- Staff API requests use the authenticated test client.
- Public submission requests first obtain a temporary portal token through contract verification.
- Object storage is isolated per test through the test storage fixture.
- Celery dispatch is mocked where the acceptance case verifies queuing rather than worker execution.
- The test data uses fictitious identifiers and sample documents.
- Test dates and timestamps are controlled where audit ordering or expiration is part of the assertion.

---

## 4. Traceability matrix

| User story | Acceptance condition | Test cases |
|---|---|---|
| US-018 | Search by contract number | TC-086 |
| US-018 | Search by client name or identification | TC-087 |
| US-018 | Search by another supported criterion | TC-088 |
| US-018 | Report no matching records | TC-089 |
| US-018 | Open a selected record | TC-090 |
| US-019 | List documents in a contract record | TC-091 |
| US-019 | View an available document | TC-092 |
| US-019 | Preserve document content while viewing | TC-093 |
| US-019 | Report an unavailable document | TC-094 |
| US-020 | Provide a download for an available document | TC-095 |
| US-020 | Preserve the downloaded document content | TC-096 |
| US-020 | Report an unavailable download | TC-097 |
| US-020 | Preserve the original record after download | TC-098 |
| US-021 | Provide a print option for an available document | TC-099 |
| US-021 | Generate print output from the selected document | TC-100 |
| US-021 | Report an unavailable document when printing | TC-101 |
| US-021 | Preserve the stored document after printing | TC-102 |
| US-022 | Expose document types available in the record | TC-103 |
| US-022 | Filter by a selected type | TC-104 |
| US-022 | Remove the type filter | TC-105 |
| US-022 | Report no documents for a selected type | TC-106 |
| US-022 | Preserve the record association after filtering | TC-107 |
| US-023 | List document audit events | TC-108 |
| US-023 | Show actor and timestamp for an event | TC-109 |
| US-023 | Show a modification event | TC-110 |
| US-023 | Show a consultation event | TC-111 |
| US-023 | Report an empty document history | TC-112 |
| US-024 | Aggregate events for the contract record | TC-113 |
| US-024 | Show actor and timestamp for a record event | TC-114 |
| US-024 | Show a modification in record history | TC-115 |
| US-024 | Show a document consultation in record history | TC-116 |
| US-024 | Report an empty record history | TC-117 |
| US-025 | Record a document action | TC-118 |
| US-025 | Record the user who acted | TC-119 |
| US-025 | Record the action timestamp | TC-120 |
| US-025 | Record before/after values for a modification | TC-121 |
| US-025 | Record a consultation and its IP address | TC-122 |
| US-026 | Accept a valid digital document | TC-123 |
| US-026 | Reject an unsupported document | TC-124 |
| US-026 | Return a submission receipt | TC-125 |
| US-026 | Queue a submitted document for processing | TC-126 |
| US-027 | Associate a valid submission with a contract | TC-127 |
| US-027 | Reject an unknown contract without creating a document | TC-128 |
| US-027 | Confirm the associated contract in the receipt | TC-129 |
| US-027 | Make the document available in the contract context | TC-130 |

---

## 5. Detailed test-case design

### US-018 — Search Contract Records

| Test case | Objective and steps | Expected result | Automated evidence |
|---|---|---|---|
| TC-086 | Query the contracts endpoint with a valid contract number. | Only the corresponding contract record is returned. | `TestUS018SearchContractRecords::test_tc086_search_by_contract_number` |
| TC-087 | Query by client name and by normalized client identification. | Each query returns the contracts associated with the specified client. | `TestUS018SearchContractRecords::test_tc087_search_by_client_name_and_identification` |
| TC-088 | Query by the supported property-address criterion. | The contract whose address matches the query is returned. | `TestUS018SearchContractRecords::test_tc088_search_by_other_criterion_property_address` |
| TC-089 | Query with a criterion that does not match a record. | The API returns HTTP 200 with an empty result count, allowing the UI to show no matches. | `TestUS018SearchContractRecords::test_tc089_search_without_matches_returns_empty_list` |
| TC-090 | Select a search result and request the contract detail and documents. | The selected contract opens and its digital record is available. | `TestUS018SearchContractRecords::test_tc090_selected_result_gives_access_to_the_record` |

### US-019 — View Document

| Test case | Objective and steps | Expected result | Automated evidence |
|---|---|---|---|
| TC-091 | Open a contract record containing three stored documents. | The record lists all associated documents. | `TestUS019ViewDocument::test_tc091_record_lists_its_documents` |
| TC-092 | Request a view URL for an available document. | The API returns a temporary URL with a 900-second expiration. | `TestUS019ViewDocument::test_tc092_selected_document_gets_a_temporary_view_url` |
| TC-093 | Request the view URL, refresh the document, and compare the stored bytes and metadata. | The original path, hash, timestamp, and file bytes remain unchanged. | `TestUS019ViewDocument::test_tc093_viewing_does_not_modify_the_stored_document` |
| TC-094 | Request a view URL for a document whose object is missing. | The API returns HTTP 404 with `file_unavailable` and creates no view audit event. | `TestUS019ViewDocument::test_tc094_unavailable_file_is_reported_and_not_audited_as_viewed` |

### US-020 — Download Document

| Test case | Objective and steps | Expected result | Automated evidence |
|---|---|---|---|
| TC-095 | Request a download URL for an available document. | The response contains a URL and the original filename. | `TestUS020DownloadDocument::test_tc095_download_returns_a_link_with_the_original_name` |
| TC-096 | Request a download URL and compare the stored object bytes. | The copy corresponds to the stored document content. | `TestUS020DownloadDocument::test_tc096_downloaded_copy_matches_the_stored_bytes` |
| TC-097 | Request a download URL for a missing object. | The API returns HTTP 404 with a clear error and creates no download event. | `TestUS020DownloadDocument::test_tc097_unavailable_file_cannot_be_downloaded` |
| TC-098 | Download a document and reload the contract record. | The original document remains present and associated with the record. | `TestUS020DownloadDocument::test_tc098_download_keeps_the_original_in_the_record` |

### US-021 — Print Document

**Backlog status:** Release 3, priority **Won't**, 3 story points, no assignee specified.

The following cases are included in the Sprint 3 test design because they are part of the supplied backlog story. They require dedicated executable acceptance methods before they can be reported as passed.

| Test case | Objective and steps | Expected result | Automated evidence |
|---|---|---|---|
| TC-099 | Select an available document and request the print action. | The system provides the print option and sends the selected document to the available browser printing function. | Dedicated acceptance method pending. |
| TC-100 | Print an existing document. | The print output uses the content of the selected document. | Dedicated acceptance method pending. |
| TC-101 | Attempt to print a document whose stored file is unavailable. | The system informs the user that the document cannot be printed. | Dedicated acceptance method pending. |
| TC-102 | Print a document and compare the stored record before and after printing. | The stored document remains unchanged. | Dedicated acceptance method pending. |

The existing browser behavior may provide complementary evidence for the visible print action, but it does not replace the four dedicated acceptance methods required by this story.

### US-022 — Filter Documents by Type

| Test case | Objective and steps | Expected result | Automated evidence |
|---|---|---|---|
| TC-103 | Open a record containing a policy, invoice, and RUT document. | The available document types are exposed. | `TestUS022FilterDocumentsByType::test_tc103_record_exposes_several_types_to_filter` |
| TC-104 | Apply the `FACTURA` document-type filter. | Only the invoice document is returned. | `TestUS022FilterDocumentsByType::test_tc104_filter_shows_only_the_selected_type` |
| TC-105 | Apply a filter and then request the record without it. | The full document list is returned again. | `TestUS022FilterDocumentsByType::test_tc105_removing_the_filter_shows_all_documents_again` |
| TC-106 | Apply a type for which the record has no documents. | The API returns an empty count and the UI can show its empty state. | `TestUS022FilterDocumentsByType::test_tc106_type_without_documents_returns_empty` |
| TC-107 | Filter by RUT and open the returned document detail. | The document remains associated with the expected contract. | `TestUS022FilterDocumentsByType::test_tc107_filtered_document_keeps_its_record` |

### US-023 — View Document Audit History

| Test case | Objective and steps | Expected result | Automated evidence |
|---|---|---|---|
| TC-108 | Create upload and consultation audit events and request document history. | The history lists the document actions in the expected order. | `TestUS023DocumentAuditHistory::test_tc108_history_lists_the_document_actions` |
| TC-109 | Create an upload event with a user and controlled timestamp. | The response identifies the user and timestamp. | `TestUS023DocumentAuditHistory::test_tc109_upload_event_shows_user_and_datetime` |
| TC-110 | Modify document metadata and request its history. | The modification event includes the after value. | `TestUS023DocumentAuditHistory::test_tc110_modification_event_is_shown` |
| TC-111 | Request a view URL and inspect the history. | The consultation event is listed. | `TestUS023DocumentAuditHistory::test_tc111_consultation_event_is_shown` |
| TC-112 | Request history for a document with no events. | The API returns HTTP 200 with count zero. | `TestUS023DocumentAuditHistory::test_tc112_document_without_events_returns_empty_history` |

### US-024 — View Record Audit History

| Test case | Objective and steps | Expected result | Automated evidence |
|---|---|---|---|
| TC-113 | Create events for two documents in one record and request record history. | The aggregated history contains both document filings. | `TestUS024RecordAuditHistory::test_tc113_record_history_aggregates_its_documents` |
| TC-114 | Create a record upload event with a controlled timestamp. | The response identifies its actor and timestamp. | `TestUS024RecordAuditHistory::test_tc114_upload_event_shows_user_and_datetime` |
| TC-115 | Modify expiration metadata and filter the record history. | The modification and after value are shown. | `TestUS024RecordAuditHistory::test_tc115_modification_event_is_shown` |
| TC-116 | Consult one document and filter by consultation action. | Only the consultation for the selected filing is returned. | `TestUS024RecordAuditHistory::test_tc116_consultation_event_is_shown` |
| TC-117 | Request history for a record without events. | The API returns HTTP 200 with count zero. | `TestUS024RecordAuditHistory::test_tc117_record_without_events_returns_empty_history` |

### US-025 — Record Document Actions

| Test case | Objective and steps | Expected result | Automated evidence |
|---|---|---|---|
| TC-118 | Download a document and inspect its audit relation. | One download action is recorded. | `TestUS025RecordDocumentActions::test_tc118_action_is_recorded_in_document_history` |
| TC-119 | Download a document as an authenticated user. | The audit event retains that user. | `TestUS025RecordDocumentActions::test_tc119_recorded_action_keeps_the_user` |
| TC-120 | Download a document and compare the event timestamp with the request time. | The timestamp falls within the request interval. | `TestUS025RecordDocumentActions::test_tc120_recorded_action_keeps_the_timestamp` |
| TC-121 | Change a metadata field and inspect the audit payload. | The payload contains the before and after values. | `TestUS025RecordDocumentActions::test_tc121_modification_is_recorded_with_before_and_after` |
| TC-122 | View a document from a request with a known remote address. | The consultation event retains the document and IP address. | `TestUS025RecordDocumentActions::test_tc122_consultation_is_recorded` |

### US-026 — Submit Digital Document

| Test case | Objective and steps | Expected result | Automated evidence |
|---|---|---|---|
| TC-123 | Verify a contract, obtain a portal token, and submit a valid PDF. | The portal accepts the document with HTTP 201. | `TestUS026SubmitDigitalDocument::test_tc123_valid_document_is_accepted` |
| TC-124 | Submit an unsupported executable file. | The portal returns HTTP 400 with a validation message and creates no document. | `TestUS026SubmitDigitalDocument::test_tc124_unsupported_document_is_rejected_with_message` |
| TC-125 | Submit a valid document and inspect the response. | The response includes a filing number beginning with `RAD-` and a receipt signature. | `TestUS026SubmitDigitalDocument::test_tc125_submission_returns_a_receipt` |
| TC-126 | Submit a valid document while executing on-commit callbacks. | The document is stored with `RECIBIDO` status and Celery dispatch is called once. | `TestUS026SubmitDigitalDocument::test_tc126_submitted_document_is_queued_for_processing` |

### US-027 — Associate Document with Contract

| Test case | Objective and steps | Expected result | Automated evidence |
|---|---|---|---|
| TC-127 | Submit a document after verifying a valid contract. | The document is assigned to the contract's digital record. | `TestUS027AssociateDocumentWithContract::test_tc127_valid_contract_identifier_associates_the_document` |
| TC-128 | Verify a nonexistent contract identifier. | The portal returns HTTP 404 and creates no document. | `TestUS027AssociateDocumentWithContract::test_tc128_unknown_contract_is_reported_and_nothing_is_created` |
| TC-129 | Submit with a valid portal token and inspect the receipt. | The receipt confirms the associated contract number. | `TestUS027AssociateDocumentWithContract::test_tc129_receipt_confirms_the_associated_contract` |
| TC-130 | Submit a document and query the contract record. | The filing is present in the contract's document context. | `TestUS027AssociateDocumentWithContract::test_tc130_associated_document_is_available_in_the_contract_context` |

---

## 6. Cases designed but not yet executable

- **TC-099 to TC-102:** the four US-021 printing cases are now included in this design page, but no dedicated methods with these identifiers exist yet in `test_sprint3_acceptance.py`.
- **US-021 — Print Document:** the story remains priority **Won't** in the supplied backlog. The interface print action can have complementary browser evidence, but the four acceptance cases still require implementation if the team wants to report this story as fully tested.
- **ZIP export:** individual download cases do not replace the separate contract-record ZIP export tests in `backend/apps/core/tests/test_export_zip.py`.
- **Live Gemini:** these cases do not call the external Gemini service. Integration behavior is covered separately and is opt-in.

TC-099–TC-102 must not be counted as failed. They are designed cases pending executable test implementation.

---

## 7. References

- [Sprint 3 MVP](Sprint-3-MVP)
- [Test Execution - Sprint 3](Test-Execution-Sprint-3)
- [Sprint 3](Sprint-3)
- Backend acceptance tests: `backend/apps/documents/tests/test_sprint3_acceptance.py`
- Backend test configuration and fixtures: `backend/apps/documents/tests/conftest.py`
- `CHANGELOG.md`
