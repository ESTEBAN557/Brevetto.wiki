[← Back to Sprint 2](Sprint-2)

# Test Case Design - Sprint 2

## Purpose

This page documents the test case design for the user stories committed in Sprint 2 of the Brevetto platform. It establishes the traceability between each user story, its acceptance criteria, the designed test cases, and the automated tests that provide their evidence.

Sprint 2 extends the document-processing pipeline delivered in Sprint 1 with eight Must-have stories across the **Document Processing**, **Document Classification**, and **Record Management** epics:

| User Story | Name | Epic | Points | Assignee |
|---|---|---|---|---|
| US-010 | Extract Text from Document | Document Processing | 5 | Santiago Sanchez Lara |
| US-011 | Process Multiple Documents | Document Processing | 5 | Isabella Bejarano López |
| US-012 | Analyze Document Content | Document Classifying | 5 | Esteban Alvarez Garcia |
| US-013 | Identify Related Contract | Document Classification | 5 | Juan David Ortiz Moncada |
| US-014 | Classify Document Type | Document Classification | 5 | Felipe Giraldo Neira |
| US-015 | Validate Document Classification | Document Classification | 3 | Santiago Sanchez Lara |
| US-016 | Store Document in Contract Record | Record Management | 3 | Isabella Bejarano López |
| US-017 | Organize Digital Records | Record Management | 3 | Esteban Alvarez Garcia |

The automated tests referenced on this page are real tests in the repository and were executed during Sprint 2. Their results are reported on the [Test Execution - Sprint 2](Test-Execution-Sprint-2) page.

---

## Scope Note

The three stories are implemented on the asynchronous processing pipeline of the `documents` app:

- **US-010 (Extract Text):** `GeminiExtractor.extract()` in `apps/documents/services/ai_extraction.py` sends the stored file bytes to Google Gemini and returns the structured information extracted from the document (multimodal OCR + extraction). The Celery task `documents.process_document_content` (`apps/documents/tasks.py`) orchestrates the reading of the source file and the invocation of the extractor.
- **US-011 (Process Multiple Documents):** `register_documents_batch()` in `apps/documents/services/ingestion.py`, exposed through `POST /api/v1/documents/batch-upload/`, registers several scanned documents in a single operation. Each document is then processed independently by its own `process_document_content` task.
- **US-012 (Analyze Document Content):** `apply_classification()` and `resolve_contract()` in `apps/documents/services/classification.py` analyze the extracted information, identify the document type and the corresponding contract, and route the result either to automatic archiving (confidence ≥ 0.85) or to human review (Human-in-the-Loop).
- **US-013 (Identify Related Contract):** `resolve_contract()` in `apps/documents/services/classification.py` matches a document to a contract by exact contract number (case-insensitive) or by the client's normalized identification when a single active contract exists; it reports `none` when nothing matches and `ambiguous` when several active contracts match.
- **US-014 (Classify Document Type):** `resolve_document_type()` maps the AI document type to the `DocumentType` catalog code (`AI_TYPE_TO_DOCUMENT_TYPE_CODE`), and `apply_classification()` assigns it to the document, falling back to `OTRO` or to human review when it cannot be determined.
- **US-015 (Validate Document Classification):** the `pending-review/` inbox and the `validate/` action (`DocumentViewSet` in `apps/documents/views.py`) let a reviewer confirm or correct the AI suggestion before the document is archived; an unvalidated document stays in `REQUIERE_REVISION` and does not reach the record.
- **US-016 (Store Document in Contract Record):** validating a document assigns it to the contract's `DigitalRecord` and moves it to `PROCESADO`; an unknown contract/type is rejected and the document is not stored.
- **US-017 (Organize Digital Records):** the contract expediente endpoint (`GET /api/v1/contracts/{id}/documents/`) returns the record's documents in chronological order (`-created_at`) and filterable by document type/category; the `Document` model default ordering is `-created_at`.

External Gemini calls are mocked in the automated suite; no network calls are made. A single real-integration test exists (`test_gemini_integration.py`) and is skipped unless `BREVETTO_RUN_INTEGRATION=1` is set.

---

## Traceability

| User Story | Acceptance Criteria | Test Cases |
|---|---|---|
| US-010 | AC-059 - Extract available text via OCR | TC-046 |
| US-010 | AC-060 - Make extracted text available for analysis | TC-050 |
| US-010 | AC-061 - Indicate when no readable text exists | TC-047 |
| US-010 | AC-062 - Report OCR failure without a false success | TC-048 |
| US-010 | AC-063 - Keep extracted text associated with the document | TC-049 |
| US-011 | AC-064 - Process all submitted documents in one operation | TC-051 |
| US-011 | AC-065 - Report successful processing of each document | TC-052 |
| US-011 | AC-066 - Identify failed documents and continue | TC-053, TC-055 |
| US-011 | AC-067 - Provide the status of each submitted document | TC-054 |
| US-011 | AC-068 - Maintain each document–information association | TC-054 |
| US-012 | AC-069 - Analyze available content and identify information | TC-056 |
| US-012 | AC-070 - Indicate when relevant information is not found | TC-057 |
| US-012 | AC-071 - Report analysis failure without a false success | TC-058 |
| US-012 | AC-072 - Make identified information available for classification | TC-059 |
| US-012 | AC-073 - Keep analysis results associated with the document | TC-060 |
| US-013 | AC-074 - Identify the related contract from available information | TC-061 |
| US-013 | AC-075 - Indicate when no related contract is identified | TC-062 |
| US-013 | AC-076 - Indicate when the contract cannot be uniquely identified | TC-063 |
| US-013 | AC-077 - Make the contract association available for the workflow | TC-064 |
| US-013 | AC-078 - Maintain the document–contract relationship | TC-065 |
| US-014 | AC-079 - Determine the appropriate document classification | TC-066 |
| US-014 | AC-080 - Indicate when the document cannot be classified | TC-067 |
| US-014 | AC-081 - Associate the classification result with the document | TC-068 |
| US-014 | AC-082 - Make the classification available for later steps | TC-069 |
| US-014 | AC-083 - Do not mark success when analysis/identification failed | TC-070 |
| US-015 | AC-084 - Allow the reviewer to review the assigned classification | TC-071 |
| US-015 | AC-085 - Accept a confirmed classification and let the document proceed | TC-071, TC-073 |
| US-015 | AC-086 - Allow modifying an incorrect classification | TC-072 |
| US-015 | AC-087 - Prevent an unvalidated document from proceeding | TC-074 |
| US-015 | AC-088 - Keep the previous classification if a change is not confirmed | TC-075 |
| US-016 | AC-089 - Store a validated document in the contract record | TC-076 |
| US-016 | AC-090 - Inform when the contract record cannot be found | TC-077 |
| US-016 | AC-091 - Preserve classification and contract association on storage | TC-078 |
| US-016 | AC-092 - Confirm the document was added to the record | TC-079 |
| US-016 | AC-093 - Prevent storage of an unvalidated document | TC-080 |
| US-017 | AC-094 - Organize the documents within the record | TC-081 |
| US-017 | AC-095 - Organize documents by document type | TC-082 |
| US-017 | AC-096 - Organize documents chronologically | TC-083 |
| US-017 | AC-097 - Display the record's documents in an organized manner | TC-084 |
| US-017 | AC-098 - Incorporate a newly added document into the organization | TC-085 |

---

## Preconditions

- The backend runs with PostgreSQL available (the test suite uses the `brevetto` database on the PostgreSQL 16 service).
- Celery task execution is available through the eager test configuration.
- Object storage is provided by Django's in-memory storage during tests (`conftest.py`), isolated per test.
- The source documents exist in storage before processing.
- External Gemini calls are mocked; tests do not use the network.

---

## US-010 — Extract Text from Document

### TC-046 - Extract text from a readable document

| Field | Value |
|---|---|
| Acceptance criteria | AC-059 |
| Flow type | Happy path |
| Objective | Verify that a readable document is sent to the extraction service and its textual information is extracted and stored. |
| Steps | 1. Store a source document. 2. Mock the extractor with readable-document metadata. 3. Execute the processing task. 4. Inspect the extracted data on the document record. |
| Expected result | The task succeeds, the extracted fields (`contract_number`, `document_type`, dates, `extracted_text_summary`, `confidence_score`) are stored on `Document.ai_extracted_data`, and the document reaches `PROCESADO`. |
| Automated evidence | `test_tasks.py::TestProcessDocumentContentTask::test_high_confidence_with_known_contract_is_auto_classified`; `test_tasks.py::TestGeminiExtractor::test_calls_sdk_with_structured_json_config` |
| Status | Passed |

### TC-047 - Document without readable text

| Field | Value |
|---|---|
| Acceptance criterion | AC-061 |
| Flow type | Alternative flow |
| Objective | Verify that when the model cannot return usable content, the extraction is not reported as a successful result. |
| Expected result | The extractor rejects empty or non-object model output and the document is not marked as successfully extracted. |
| Automated evidence | `test_tasks.py::TestAIExtractionParsing::test_parse_rejects_invalid_json_and_non_objects` |
| Status | Passed |

### TC-048 - OCR processing failure

| Field | Value |
|---|---|
| Acceptance criterion | AC-062 |
| Flow type | Alternative flow |
| Objective | Verify that an unrecoverable extraction failure is represented as a failed state and never as a successful extraction. |
| Expected result | After the configured retries the task fails, the document status becomes `FALLIDO`, and the audit entry records the error and retry count. |
| Automated evidence | `test_tasks.py::TestProcessDocumentContentTask::test_persistent_error_marks_document_failed_after_max_retries`; `test_tasks.py::TestGeminiExtractor::test_sdk_errors_are_wrapped_as_retryable` |
| Status | Passed |

### TC-049 - Extracted text stays associated with the source document

| Field | Value |
|---|---|
| Acceptance criterion | AC-063 |
| Flow type | Happy path |
| Objective | Verify that the extracted text and metadata remain attached to the document they came from. |
| Expected result | The extracted payload, confidence score, document type, and dates are persisted on the same `Document` record; the original source file is preserved. |
| Automated evidence | `test_tasks.py::TestProcessDocumentContentTask::test_high_confidence_with_known_contract_is_auto_classified`; `test_tasks.py::TestProcessDocumentContentTask::test_persistent_error_marks_document_failed_after_max_retries` |
| Status | Passed |

### TC-050 - Make the extracted text available for the next stage

| Field | Value |
|---|---|
| Acceptance criterion | AC-060 |
| Flow type | Happy path |
| Objective | Verify that the extracted information is available for the subsequent analysis and classification step. |
| Expected result | The classification stage consumes the extracted fields; the intermediate `PROCESANDO` state is exposed while the model runs, and the extracted data is readable afterwards. |
| Automated evidence | `test_tasks.py::TestProcessDocumentContentTask::test_status_is_processing_while_model_runs`; `test_documents_api.py::TestDocumentQueries::test_retrieve_exposes_full_metadata` |
| Status | Passed |

---

## US-011 — Process Multiple Documents

### TC-051 - Submit multiple documents in a single operation

| Field | Value |
|---|---|
| Acceptance criterion | AC-064 |
| Flow type | Happy path |
| Objective | Verify that several scanned documents submitted in one request are all registered and queued for processing. |
| Steps | 1. Build several valid files. 2. POST them to `/api/v1/documents/batch-upload/`. 3. Inspect the response and the created records. |
| Expected result | The endpoint responds `202 Accepted`, registers every file with a unique sequential filing number, and queues one processing task per document. |
| Automated evidence | `test_upload_api.py::TestBatchUpload::test_batch_upload_registers_every_file` |
| Status | Passed |

### TC-052 - All documents processed successfully

| Field | Value |
|---|---|
| Acceptance criterion | AC-065 |
| Flow type | Happy path |
| Objective | Verify that when every submitted file is valid, the operation reports successful reception for each document. |
| Expected result | Each item in the response is reported with `RECIBIDO` status, a distinct filing number, and an independent audit `CARGA` entry; one processing task is dispatched per document. |
| Automated evidence | `test_upload_api.py::TestBatchUpload::test_batch_upload_registers_every_file` |
| Status | Passed |

### TC-053 - One document cannot be processed

| Field | Value |
|---|---|
| Acceptance criterion | AC-066 |
| Flow type | Alternative flow |
| Objective | Verify behavior when one file in the batch is invalid. |
| Expected result | The batch validates every file before registering any; an invalid file is reported through the `files` error and no partial, inconsistent state is persisted. The per-document AI pipeline independently routes a document it cannot classify to `REQUIERE_REVISION` without stopping the others. |
| Automated evidence | `test_upload_api.py::TestBatchUpload::test_batch_is_rejected_entirely_if_one_file_is_invalid`; `test_tasks.py::TestProcessDocumentContentTask::test_ai_not_configured_sends_document_to_review_without_failing` |
| Status | Passed |

### TC-054 - Verify results and individual associations

| Field | Value |
|---|---|
| Acceptance criteria | AC-067, AC-068 |
| Flow type | Happy path |
| Objective | Verify that after a batch operation each document carries its own status and its association with the corresponding contract/record. |
| Expected result | When the batch is linked to a contract, every registered document is attached to that contract's digital record, and each document keeps its own filing number and status. |
| Automated evidence | `test_upload_api.py::TestBatchUpload::test_batch_with_contract_links_all_documents`; `test_upload_api.py::TestBatchUpload::test_batch_upload_registers_every_file` |
| Status | Passed |

### TC-055 - Several documents cannot be processed

| Field | Value |
|---|---|
| Acceptance criterion | AC-066 |
| Flow type | Alternative flow |
| Objective | Verify that the operation reports the status of each document independently and that empty or malformed submissions are rejected consistently. |
| Expected result | A batch with no files is rejected with a `files` error; otherwise each document is reported independently and a failure in one document's AI processing does not affect the others. |
| Automated evidence | `test_upload_api.py::TestBatchUpload::test_batch_requires_at_least_one_file`; `test_tasks.py::TestProcessDocumentContentTask::test_high_confidence_but_unknown_contract_goes_to_review` |
| Status | Passed |

---

## US-012 — Analyze Document Content

### TC-056 - Analyze a document with relevant information

| Field | Value |
|---|---|
| Acceptance criterion | AC-069 |
| Flow type | Happy path |
| Objective | Verify that the content analysis identifies the relevant information and resolves the corresponding contract. |
| Steps | 1. Provide extracted content with a known contract number. 2. Run the classification. 3. Inspect the resolution and the document type. |
| Expected result | The analysis identifies the document type and resolves the contract (by contract number or by client identification), and the document reaches `PROCESADO` with its digital record assigned. |
| Automated evidence | `test_tasks.py::TestProcessDocumentContentTask::test_high_confidence_with_known_contract_is_auto_classified`; `test_tasks.py::TestClassificationService::test_resolve_contract_is_case_insensitive`; `test_tasks.py::TestProcessDocumentContentTask::test_contract_resolved_by_client_identification` |
| Status | Passed |

### TC-057 - Document without sufficient information

| Field | Value |
|---|---|
| Acceptance criterion | AC-070 |
| Flow type | Alternative flow |
| Objective | Verify that when the content does not allow a confident analysis, the system indicates that relevant information could not be identified. |
| Expected result | Low-confidence results, unknown contracts, ambiguous matches, or too-short identifications route the document to `REQUIERE_REVISION` (Human-in-the-Loop) with the reason recorded in the audit log. |
| Automated evidence | `test_tasks.py::TestProcessDocumentContentTask::test_low_confidence_goes_to_human_review`; `test_tasks.py::TestProcessDocumentContentTask::test_ambiguous_client_with_several_active_contracts_goes_to_review`; `test_tasks.py::TestClassificationService::test_short_identifications_are_ignored` |
| Status | Passed |

### TC-058 - Error during content analysis

| Field | Value |
|---|---|
| Acceptance criterion | AC-071 |
| Flow type | Alternative flow |
| Objective | Verify that an error during analysis is reported and the analysis is not marked as successfully completed. |
| Expected result | An unconfigured or failing AI sends the document to review without failing the task; an authentication error is not retried and routes to `REQUIERE_REVISION`; the audit log records the reason (`ai_unavailable`, `ai_auth_error`). |
| Automated evidence | `test_tasks.py::TestProcessDocumentContentTask::test_ai_not_configured_sends_document_to_review_without_failing`; `test_tasks.py::TestProcessDocumentContentTask::test_invalid_api_key_sends_document_to_review_without_retrying` |
| Status | Passed |

### TC-059 - Verify results available for classification

| Field | Value |
|---|---|
| Acceptance criterion | AC-072 |
| Flow type | Happy path |
| Objective | Verify that the identified information is available for the classification process and the confidence threshold is applied correctly. |
| Expected result | A confidence score of exactly 0.85 is accepted (inclusive threshold) and the document is archived; the classification keeps existing dates when the model does not provide new ones. |
| Automated evidence | `test_tasks.py::TestProcessDocumentContentTask::test_threshold_is_inclusive`; `test_tasks.py::TestClassificationService::test_apply_classification_keeps_existing_dates_when_ai_has_none` |
| Status | Passed |

### TC-060 - Analysis results stay associated with the document

| Field | Value |
|---|---|
| Acceptance criterion | AC-073 |
| Flow type | Happy path |
| Objective | Verify that the analysis results remain associated with the document after a successful content analysis and are visible through the API. |
| Expected result | The processed document stores the extracted data, confidence, document type, dates, and resolved digital record; the detail API exposes `processing_status`, `ai_extracted_data`, and `ai_confidence_score`. |
| Automated evidence | `test_tasks.py::TestProcessDocumentContentTask::test_high_confidence_with_known_contract_is_auto_classified`; `test_documents_api.py::TestDocumentQueries::test_retrieve_exposes_full_metadata` |
| Status | Passed |

---

## US-013 — Identify Related Contract

### TC-061 - Document matching an existing contract

| Field | Value |
|---|---|
| Acceptance criterion | AC-074 |
| Flow type | Happy path |
| Objective | Verify that a document whose information matches a contract is resolved to that contract. |
| Expected result | `resolve_contract()` returns the contract by `contract_number` (case-insensitive) or by `client_identification`; the document is archived under that contract's digital record. |
| Automated evidence | `test_tasks.py::TestClassificationService::test_resolve_contract_is_case_insensitive`; `test_tasks.py::TestProcessDocumentContentTask::test_contract_resolved_by_client_identification` |
| Status | Passed |

### TC-062 - Document matching no contract

| Field | Value |
|---|---|
| Acceptance criterion | AC-075 |
| Flow type | Alternative flow |
| Objective | Verify that a document with no matching contract is reported as unresolved. |
| Expected result | The resolution method is `none` (or a too-short identification is ignored); the document is routed to `REQUIERE_REVISION` with reason `contract_not_found`. |
| Automated evidence | `test_tasks.py::TestProcessDocumentContentTask::test_high_confidence_but_unknown_contract_goes_to_review`; `test_tasks.py::TestClassificationService::test_short_identifications_are_ignored` |
| Status | Passed |

### TC-063 - Document matching more than one contract

| Field | Value |
|---|---|
| Acceptance criterion | AC-076 |
| Flow type | Alternative flow |
| Objective | Verify that an ambiguous match is not auto-associated. |
| Expected result | When a client has several active contracts, the resolution method is `ambiguous`, the document goes to `REQUIERE_REVISION` with reason `ambiguous_contract`, and the candidate count is recorded. |
| Automated evidence | `test_tasks.py::TestProcessDocumentContentTask::test_ambiguous_client_with_several_active_contracts_goes_to_review` |
| Status | Passed |

### TC-064 - Identified contract made available for association

| Field | Value |
|---|---|
| Acceptance criterion | AC-077 |
| Flow type | Happy path |
| Objective | Verify that a resolved contract is used to associate the document. |
| Expected result | The document's `digital_record` is set to the resolved contract's record and the audit log records the resolution method. |
| Automated evidence | `test_tasks.py::TestProcessDocumentContentTask::test_high_confidence_with_known_contract_is_auto_classified` |
| Status | Passed |

### TC-065 - Document stays associated with the identified contract

| Field | Value |
|---|---|
| Acceptance criterion | AC-078 |
| Flow type | Happy path |
| Objective | Verify that the document–contract relationship persists and is retrievable. |
| Expected result | The processed document keeps its `digital_record`, and the contract expediente lists it; terminated contracts are not matched by identification. |
| Automated evidence | `test_api.py::TestContractsApi::test_contract_documents_returns_expediente_with_filters`; `test_tasks.py::TestClassificationService::test_terminated_contracts_are_not_matched_by_identification` |
| Status | Passed |

---

## US-014 — Classify Document Type

### TC-066 - Classify with sufficient information

| Field | Value |
|---|---|
| Acceptance criterion | AC-079 |
| Flow type | Happy path |
| Objective | Verify that the AI document type is mapped to the catalog and assigned to the document. |
| Expected result | `resolve_document_type()` maps e.g. `POLIZA → POLIZA_CUMPLIMIENTO`; the document stores the resolved `document_type`. |
| Automated evidence | `test_tasks.py::TestProcessDocumentContentTask::test_high_confidence_with_known_contract_is_auto_classified` |
| Status | Passed |

### TC-067 - Classify without sufficient information

| Field | Value |
|---|---|
| Acceptance criterion | AC-080 |
| Flow type | Alternative flow |
| Objective | Verify behavior when the type cannot be determined or confidence is too low. |
| Expected result | An unknown/low-confidence type routes the document to `REQUIERE_REVISION`; the normalizer defaults an unknown type to `OTRO`. |
| Automated evidence | `test_tasks.py::TestProcessDocumentContentTask::test_low_confidence_goes_to_human_review`; `test_tasks.py::TestAIExtractionParsing::test_normalize_clamps_confidence_and_defaults_type` |
| Status | Passed |

### TC-068 - Classification result associated with the document

| Field | Value |
|---|---|
| Acceptance criterion | AC-081 |
| Flow type | Happy path |
| Objective | Verify that the assigned classification is stored on the document. |
| Expected result | The document's `document_type` and `ai_extracted_data` are persisted; existing dates are kept when the model provides none. |
| Automated evidence | `test_tasks.py::TestClassificationService::test_apply_classification_keeps_existing_dates_when_ai_has_none` |
| Status | Passed |

### TC-069 - Classification available for later steps

| Field | Value |
|---|---|
| Acceptance criterion | AC-082 |
| Flow type | Happy path |
| Objective | Verify that the classification is visible through the API for organization and registration. |
| Expected result | The document detail exposes the document type, status, and extracted data. |
| Automated evidence | `test_documents_api.py::TestDocumentQueries::test_retrieve_exposes_full_metadata`; `test_documents_api.py::TestDocumentQueries::test_retrieve_exposes_processing_status_and_extracted_information` |
| Status | Passed |

### TC-070 - Classify after a failed analysis/identification

| Field | Value |
|---|---|
| Acceptance criterion | AC-083 |
| Flow type | Alternative flow |
| Objective | Verify that a failed upstream step never yields a false "classified" result. |
| Expected result | Unavailable/failing AI routes the document to review (never auto-classified); persistent failure marks it `FALLIDO`. |
| Automated evidence | `test_tasks.py::TestProcessDocumentContentTask::test_ai_not_configured_sends_document_to_review_without_failing`; `test_tasks.py::TestProcessDocumentContentTask::test_persistent_error_marks_document_failed_after_max_retries` |
| Status | Passed |

---

## US-015 — Validate Document Classification

### TC-071 - Review and confirm a classification

| Field | Value |
|---|---|
| Acceptance criteria | AC-084, AC-085 |
| Flow type | Happy path |
| Objective | Verify that a reviewer can see the AI suggestion and confirm it so the document proceeds to the record. |
| Expected result | The `pending-review/` inbox lists the document with its AI suggestion; confirming via `validate/` archives it (`PROCESADO`) in the contract record. |
| Automated evidence | `test_documents_api.py::TestPendingReviewInbox::test_lists_only_documents_needing_review`; `test_documents_api.py::TestHumanValidation::test_validate_archives_document_in_contract_record` |
| Status | Passed |

### TC-072 - Review and modify an incorrect classification

| Field | Value |
|---|---|
| Acceptance criterion | AC-086 |
| Flow type | Happy path |
| Objective | Verify that the reviewer can change the suggested type/contract before archiving. |
| Expected result | Validating with a different document type/contract updates the document accordingly and records before/after in the audit log. |
| Automated evidence | `test_documents_api.py::TestHumanValidation::test_validate_without_expiration_is_fine_for_invoices`; `test_documents_api.py::TestHumanValidation::test_validate_archives_document_in_contract_record` |
| Status | Passed |

### TC-073 - Confirm a corrected classification

| Field | Value |
|---|---|
| Acceptance criterion | AC-085 |
| Flow type | Happy path |
| Objective | Verify that a corrected, valid classification is accepted and lets the document proceed. |
| Expected result | A valid correction returns `PROCESADO`; business rules are enforced (types that require an expiration date must supply one). |
| Automated evidence | `test_documents_api.py::TestHumanValidation::test_validate_requires_expiration_for_types_with_validity` |
| Status | Passed |

### TC-074 - Prevent proceeding without validation

| Field | Value |
|---|---|
| Acceptance criterion | AC-087 |
| Flow type | Alternative flow |
| Objective | Verify that an unvalidated or invalid-validation document does not reach the record. |
| Expected result | Validation with a missing required field or an unknown contract is rejected (`400`) and the document stays in `REQUIERE_REVISION`. |
| Automated evidence | `test_documents_api.py::TestHumanValidation::test_validate_requires_expiration_for_types_with_validity`; `test_documents_api.py::TestHumanValidation::test_validate_rejects_unknown_contract_or_type` |
| Status | Passed |

### TC-075 - Cancel a correction before confirming

| Field | Value |
|---|---|
| Acceptance criterion | AC-088 |
| Flow type | Alternative flow |
| Objective | Verify that an unconfirmed change does not alter the stored classification. |
| Expected result | A rejected `validate/` request (invalid payload) applies no change; the document keeps its previous `REQUIERE_REVISION` state and prior classification. |
| Automated evidence | `test_documents_api.py::TestHumanValidation::test_validate_requires_expiration_for_types_with_validity` |
| Status | Passed |
| Note | There is no separate draft/cancel endpoint; "cancel" is covered by the server rejecting an unconfirmed/invalid change and leaving the stored classification unchanged. |

---

## US-016 — Store Document in Contract Record

### TC-076 - Store a validated document in an existing record

| Field | Value |
|---|---|
| Acceptance criterion | AC-089 |
| Flow type | Happy path |
| Objective | Verify that validating a document stores it in the corresponding contract's digital file. |
| Expected result | After `validate/`, the document's `digital_record` equals the contract's record and its status is `PROCESADO`. |
| Automated evidence | `test_documents_api.py::TestHumanValidation::test_validate_archives_document_in_contract_record` |
| Status | Passed |

### TC-077 - Contract record cannot be found

| Field | Value |
|---|---|
| Acceptance criterion | AC-090 |
| Flow type | Alternative flow |
| Objective | Verify that storage is prevented when the target contract does not exist. |
| Expected result | Validating against an unknown contract returns `400` with a `contract_id` error and the document is not stored. |
| Automated evidence | `test_documents_api.py::TestHumanValidation::test_validate_rejects_unknown_contract_or_type` |
| Status | Passed |

### TC-078 - Verify classification and association after storage

| Field | Value |
|---|---|
| Acceptance criterion | AC-091 |
| Flow type | Happy path |
| Objective | Verify that the stored document keeps its validated type and contract association. |
| Expected result | The archived document retains its `document_type` and `digital_record`; an audit `VALIDACION_HUMANA` entry records the change. |
| Automated evidence | `test_documents_api.py::TestHumanValidation::test_validate_archives_document_in_contract_record` |
| Status | Passed |

### TC-079 - Confirm successful storage

| Field | Value |
|---|---|
| Acceptance criterion | AC-092 |
| Flow type | Happy path |
| Objective | Verify that the operation confirms the document was added to the record. |
| Expected result | The `validate/` response returns `200` with the document's final state (`PROCESADO`, contract number, document type). |
| Automated evidence | `test_documents_api.py::TestHumanValidation::test_validate_archives_document_in_contract_record` |
| Status | Passed |

### TC-080 - Prevent storing an unvalidated document

| Field | Value |
|---|---|
| Acceptance criterion | AC-093 |
| Flow type | Alternative flow |
| Objective | Verify that a document whose validation does not pass the business rules is not stored. |
| Expected result | When a required expiration date is missing, validation is rejected (`400`) and the document remains in `REQUIERE_REVISION`, not archived. |
| Automated evidence | `test_documents_api.py::TestHumanValidation::test_validate_requires_expiration_for_types_with_validity` |
| Status | Passed |

---

## US-017 — Organize Digital Records

### TC-081 - Add multiple documents to the same record

| Field | Value |
|---|---|
| Acceptance criterion | AC-094 |
| Flow type | Happy path |
| Objective | Verify that multiple documents linked to a contract are organized within its record. |
| Expected result | A batch linked to a contract attaches every document to that contract's digital record; the expediente lists them. |
| Automated evidence | `test_upload_api.py::TestBatchUpload::test_batch_with_contract_links_all_documents`; `test_api.py::TestContractsApi::test_contract_documents_returns_expediente_with_filters` |
| Status | Passed |

### TC-082 - Record with documents of different types

| Field | Value |
|---|---|
| Acceptance criterion | AC-095 |
| Flow type | Happy path |
| Objective | Verify that the record can be organized/filtered by document type. |
| Expected result | The expediente endpoint filters by `document_type` and `category`, returning the matching documents. |
| Automated evidence | `test_api.py::TestContractsApi::test_contract_documents_returns_expediente_with_filters` |
| Status | Passed |

### TC-083 - Record with documents received at different times

| Field | Value |
|---|---|
| Acceptance criterion | AC-096 |
| Flow type | Happy path |
| Objective | Verify that the record organizes documents chronologically. |
| Expected result | The expediente endpoint orders documents by `-created_at` (newest first); the `Document` model default ordering is `-created_at`. |
| Automated evidence | `test_documents_api.py::TestDocumentQueries::test_list_is_paginated_and_newest_first` (default `-created_at` ordering); contract expediente `order_by("-created_at")` in `apps/core/views.py` |
| Status | Passed |

### TC-084 - Access a record and review its documents

| Field | Value |
|---|---|
| Acceptance criterion | AC-097 |
| Flow type | Happy path |
| Objective | Verify that accessing a record returns its associated documents in an organized manner. |
| Expected result | `GET /api/v1/contracts/{id}/documents/` returns the record's documents; the audit trail aggregates the record's document activity. |
| Automated evidence | `test_api.py::TestContractsApi::test_contract_documents_returns_expediente_with_filters`; `test_api.py::TestContractsApi::test_contract_audit_trail_aggregates_document_logs` |
| Status | Passed |

### TC-085 - Add a new document to an existing record

| Field | Value |
|---|---|
| Acceptance criterion | AC-098 |
| Flow type | Happy path |
| Objective | Verify that a newly added document is associated with the record and incorporated into its organization. |
| Expected result | Uploading or validating a document with a contract attaches it to the record's digital file and it appears in the expediente listing. |
| Automated evidence | `test_upload_api.py::TestDocumentUpload::test_upload_with_contract_stores_file_in_record_prefix`; `test_documents_api.py::TestHumanValidation::test_validate_archives_document_in_contract_record` |
| Status | Passed |

---

## Test Design Totals

| Metric | Value |
|---|---|
| User stories covered | 8 (US-010 to US-017) |
| Test cases designed | 40 (TC-046 to TC-085) |
| Acceptance criteria covered | AC-059 to AC-098 |
| Flow types | Happy path and alternative flow |
| Minimum per functionality | At least one happy path and one alternative flow |
| Primary automation | pytest / pytest-django |
| External AI behavior | Mocked; no network calls in tests |

Each story has at least two test cases covering a happy path and an alternative flow, as required by the Sprint 2 master document.

### Note on US-015 and the "cancel correction" behavior

The platform implements classification validation as a server-side confirm/correct action (`validate/`), not as a separate client-side draft with an explicit cancel step. TC-075 therefore verifies the equivalent guarantee: an unconfirmed or invalid change is not applied and the document keeps its stored classification. A dedicated draft/cancel UI flow, if required for the final product, would be a follow-up backlog item.

---

## Traceability Model

```mermaid
flowchart LR
    HU[User Story] --> AC[Acceptance Criteria]
    AC --> TC[Test Case]
    TC --> AT[Automated Test]
    AT --> EX[Execution Result]
    EX --> BUG[Bug / Gap, if any]
```

---

## References

- [Test Execution - Sprint 2](Test-Execution-Sprint-2) — execution results and evidence.
- [Automated Testing Strategy](Automated-Testing-Strategy) — test types and rationale.
- [Automated Test Execution](Automated-Test-Execution) — suite execution, coverage, and static analysis.
- Backend automated tests: `backend/apps/documents/tests/test_tasks.py`, `test_upload_api.py`, `test_documents_api.py`; `backend/apps/core/tests/test_api.py`.
- Implementation: `backend/apps/documents/services/ai_extraction.py`, `classification.py`, `ingestion.py`, `backend/apps/documents/tasks.py`, `backend/apps/documents/views.py`, `backend/apps/core/views.py`.
