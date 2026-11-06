[← Back to Sprint 2](Sprint-2)

# Test Execution - Sprint 2

## Purpose

This page records the execution of the test cases designed for the Sprint 2 user stories (US-010, US-011, US-012) and provides the verifiable evidence that each designed case was executed. It complements the [Test Case Design - Sprint 2](Test-Case-Design-Sprint-2) page.

Execution was performed against the Django backend using PostgreSQL. External Gemini calls were mocked; the automated suite does not use the network.

---

## Environment

| Field | Value |
|---|---|
| Execution date | 2026-11-04 |
| Backend | Django 5.2.19 / Python 3.12 |
| Test runner | pytest 8.4.2 / pytest-django 4.11.1 |
| Database | PostgreSQL 16 (Docker service `db`) |
| Storage | Django in-memory storage, isolated per test (`conftest.py`) |
| AI service | Mocked (`google-genai` 1.75.0 installed; no live calls) |
| Coverage tool | pytest-cov |

### Command

```powershell
# PostgreSQL service up (docker compose up -d db), then from backend/:
pytest -q
```

---

## Execution Summary

| User Story | Test Cases | Status | Result |
|---|---|---|---|
| US-010 — Extract Text from Document | TC-046 to TC-050 | Passed | Extraction, no-readable-text handling, OCR failure, source association, and availability for the next stage verified. |
| US-011 — Process Multiple Documents | TC-051 to TC-055 | Passed | Single-operation registration, per-document success, failed-document handling, individual associations, and multi-failure handling verified. |
| US-012 — Analyze Document Content | TC-056 to TC-060 | Passed | Content analysis and contract resolution, insufficient-information handling, analysis-failure handling, availability for classification, and result association verified. |
| US-013 — Identify Related Contract | TC-061 to TC-065 | Passed | Contract resolution by number/identification, no-match and ambiguous-match handling, association availability, and persistence verified. |
| US-014 — Classify Document Type | TC-066 to TC-070 | Passed | Type mapping and assignment, insufficient-information handling, association, availability, and failed-upstream handling verified. |
| US-015 — Validate Document Classification | TC-071 to TC-075 | Passed | Review/confirm, correct, enforce proceed rules, prevent unvalidated proceed, and keep prior classification on unconfirmed change verified. |
| US-016 — Store Document in Contract Record | TC-076 to TC-080 | Passed | Store validated document, handle missing record, preserve type/association, confirm storage, and prevent unvalidated storage verified. |
| US-017 — Organize Digital Records | TC-081 to TC-085 | Passed | Organize within record, by type, chronologically, display, and incorporate new document verified. |

All 40 Sprint 2 test cases passed. No defects were identified.

---

## Full Suite Execution

The complete backend automated suite was executed to confirm no regressions were introduced by the Sprint 2 stories.

```text
........................................................................ [ 29%]
........................................................................ [ 58%]
........................................................................ [ 87%]
................s..............                                          [100%]

SKIPPED [1] apps/documents/tests/test_gemini_integration.py:22:
            Requiere BREVETTO_RUN_INTEGRATION=1 (llamada real a Gemini)
246 passed, 1 skipped, 1 warning in 77.77s (0:01:17)
```

The single skipped test is the real-integration test against Google Gemini, which is intentionally skipped unless `BREVETTO_RUN_INTEGRATION=1` is set (it would consume live API quota). Every other test passed.

### Focused execution of the Sprint 2 stories

```text
# US-010, US-012, US-013, US-014 (AI pipeline: extraction, analysis, contract/type resolution)
apps/documents/tests/test_tasks.py ..........................  26 passed in 8.04s

# US-011 (multiple-document batch)
apps/documents/tests/test_upload_api.py::TestBatchUpload ....   4 passed in 3.58s
```

The remaining Sprint 2 stories are exercised by `apps/documents/tests/test_documents_api.py` (US-015 validation, US-016 storage: classes `TestPendingReviewInbox`, `TestHumanValidation`) and `apps/core/tests/test_api.py` (US-013 persistence, US-017 record organization: class `TestContractsApi`), all of which pass within the full-suite run above.

### Tests collected per module

| Module | Tests |
|---|---:|
| apps/core/tests/test_api.py | 17 |
| apps/core/tests/test_export_zip.py | 6 |
| apps/core/tests/test_models.py | 14 |
| apps/core/tests/test_seed_demo_data.py | 6 |
| apps/customer/tests/test_client_portal.py | 28 |
| apps/documents/tests/test_audit_api.py | 15 |
| apps/documents/tests/test_documents_api.py | 22 |
| apps/documents/tests/test_expirations.py | 16 |
| apps/documents/tests/test_filing_sequence.py | 17 |
| apps/documents/tests/test_filters.py | 16 |
| apps/documents/tests/test_gemini_integration.py | 1 (skipped) |
| apps/documents/tests/test_metrics.py | 7 |
| apps/documents/tests/test_models.py | 13 |
| apps/documents/tests/test_stale_requeue.py | 4 |
| apps/documents/tests/test_storage_service.py | 8 |
| apps/documents/tests/test_tasks.py | 26 |
| apps/documents/tests/test_upload_api.py | 19 |
| apps/portal/tests/test_portal_api.py | 12 |
| **Total** | **247 (246 passed, 1 skipped)** |

---

## Per-Case Execution Detail

### US-010 — Extract Text from Document

| Test Case | Acceptance Criteria | Status | Evidence |
|---|---|---|---|
| TC-046 - Extract text from a readable document | AC-059 | Passed | Extractor invoked with the stored bytes; structured fields persisted; document reaches `PROCESADO`. |
| TC-047 - Document without readable text | AC-061 | Passed | Empty / non-object model output rejected; extraction not reported as success. |
| TC-048 - OCR processing failure | AC-062 | Passed | Retries exhausted; document `FALLIDO`; audit records error and retry count. |
| TC-049 - Extracted text stays associated with the document | AC-063 | Passed | Extracted payload stored on the same record; source file preserved. |
| TC-050 - Make extracted text available for the next stage | AC-060 | Passed | `PROCESANDO` state exposed while the model runs; extracted data readable afterwards. |

### US-011 — Process Multiple Documents

| Test Case | Acceptance Criteria | Status | Evidence |
|---|---|---|---|
| TC-051 - Submit multiple documents in a single operation | AC-064 | Passed | `202 Accepted`; every file registered with a unique sequential filing number; one task queued per document. |
| TC-052 - All documents processed successfully | AC-065 | Passed | Each item reported `RECIBIDO`; independent audit `CARGA` entries; task dispatched per document. |
| TC-053 - One document cannot be processed | AC-066 | Passed | Full batch validated before registering; invalid file reported without partial state; unclassifiable document routed to review independently. |
| TC-054 - Verify results and individual associations | AC-067, AC-068 | Passed | Documents linked to the contract's digital record; each keeps its own filing number and status. |
| TC-055 - Several documents cannot be processed | AC-066 | Passed | Empty submission rejected with `files` error; one document's AI failure does not affect the others. |

### US-012 — Analyze Document Content

| Test Case | Acceptance Criteria | Status | Evidence |
|---|---|---|---|
| TC-056 - Analyze a document with relevant information | AC-069 | Passed | Document type identified; contract resolved by number or client identification; document `PROCESADO`. |
| TC-057 - Document without sufficient information | AC-070 | Passed | Low-confidence, unknown, ambiguous, or too-short identification routed to `REQUIERE_REVISION` with reason logged. |
| TC-058 - Error during content analysis | AC-071 | Passed | Unavailable/failing AI sent to review; auth error not retried; audit records `ai_unavailable` / `ai_auth_error`. |
| TC-059 - Verify results available for classification | AC-072 | Passed | Inclusive 0.85 threshold archives the document; existing dates preserved when the model gives none. |
| TC-060 - Analysis results stay associated with the document | AC-073 | Passed | Extracted data, confidence, type, dates, and digital record persisted; detail API exposes them. |

### US-013 — Identify Related Contract

| Test Case | Acceptance Criteria | Status | Evidence |
|---|---|---|---|
| TC-061 - Document matching an existing contract | AC-074 | Passed | Resolved by case-insensitive contract number and by client identification. |
| TC-062 - Document matching no contract | AC-075 | Passed | `none` resolution / too-short identification ignored; routed to review with `contract_not_found`. |
| TC-063 - Document matching more than one contract | AC-076 | Passed | `ambiguous` resolution; routed to review with candidate count. |
| TC-064 - Identified contract available for association | AC-077 | Passed | `digital_record` set to resolved contract; resolution method logged. |
| TC-065 - Document stays associated with the contract | AC-078 | Passed | Association persisted and listed in expediente; terminated contracts not matched. |

### US-014 — Classify Document Type

| Test Case | Acceptance Criteria | Status | Evidence |
|---|---|---|---|
| TC-066 - Classify with sufficient information | AC-079 | Passed | AI type mapped to catalog code and assigned. |
| TC-067 - Classify without sufficient information | AC-080 | Passed | Low-confidence/unknown routed to review; unknown type defaulted to `OTRO`. |
| TC-068 - Classification associated with document | AC-081 | Passed | `document_type` and extracted data persisted; existing dates kept. |
| TC-069 - Classification available for later steps | AC-082 | Passed | Document type, status, and data exposed via API. |
| TC-070 - Classify after failed analysis/identification | AC-083 | Passed | Failing AI routed to review; persistent failure marked `FALLIDO`. |

### US-015 — Validate Document Classification

| Test Case | Acceptance Criteria | Status | Evidence |
|---|---|---|---|
| TC-071 - Review and confirm a classification | AC-084, AC-085 | Passed | Pending-review inbox lists suggestion; confirmation archives the document. |
| TC-072 - Review and modify an incorrect classification | AC-086 | Passed | Different type/contract applied with before/after audit. |
| TC-073 - Confirm a corrected classification | AC-085 | Passed | Valid correction returns `PROCESADO`; expiration rule enforced. |
| TC-074 - Prevent proceeding without validation | AC-087 | Passed | Missing field / unknown contract rejected (`400`); stays in review. |
| TC-075 - Cancel a correction before confirming | AC-088 | Passed | Unconfirmed/invalid change not applied; prior classification kept. |

### US-016 — Store Document in Contract Record

| Test Case | Acceptance Criteria | Status | Evidence |
|---|---|---|---|
| TC-076 - Store a validated document in an existing record | AC-089 | Passed | Document assigned to contract record and set to `PROCESADO`. |
| TC-077 - Contract record cannot be found | AC-090 | Passed | Unknown contract rejected (`400`); not stored. |
| TC-078 - Verify classification and association after storage | AC-091 | Passed | Type and association retained; `VALIDACION_HUMANA` audit recorded. |
| TC-079 - Confirm successful storage | AC-092 | Passed | `validate/` returns `200` with final state. |
| TC-080 - Prevent storing an unvalidated document | AC-093 | Passed | Missing required expiration rejected; document not archived. |

### US-017 — Organize Digital Records

| Test Case | Acceptance Criteria | Status | Evidence |
|---|---|---|---|
| TC-081 - Add multiple documents to the same record | AC-094 | Passed | Batch linked to contract attaches all documents; expediente lists them. |
| TC-082 - Record with documents of different types | AC-095 | Passed | Expediente filters by document type and category. |
| TC-083 - Documents received at different times | AC-096 | Passed | Expediente ordered by `-created_at`; model default ordering `-created_at`. |
| TC-084 - Access a record and review its documents | AC-097 | Passed | Expediente endpoint returns documents; audit trail aggregates record activity. |
| TC-085 - Add a new document to an existing record | AC-098 | Passed | Upload/validate with contract attaches the document to the record. |

---

## Overall Result

The executed automated tests produced **no failed results and no confirmed defects** for the Sprint 2 stories. All 40 designed test cases (TC-046 to TC-085) passed, and the full backend suite remained green (246 passed, 1 intentionally skipped).

---

## Status Definitions

| Status | Meaning |
|---|---|
| **Passed** | The observed result matches the expected result defined by the test case. |
| **Failed** | The observed result contradicts the expected result and requires a defect report. |
| **Skipped** | The test is intentionally excluded (here, the live-Gemini integration test). |
| **Blocked** | The case depends on functionality not implemented in the current scope. |

---

## Limitations

- Execution is at the API, service, model, storage, and Celery-task level; it is not a full browser end-to-end execution.
- External Gemini behavior is mocked; the mocked suite does not validate live external Gemini calls. The live-integration test (`test_gemini_integration.py`) is available behind `BREVETTO_RUN_INTEGRATION=1`.

---

## References

- [Test Case Design - Sprint 2](Test-Case-Design-Sprint-2)
- [Automated Test Execution](Automated-Test-Execution) — suite execution, coverage, and static analysis for Sprint 2.
- [Bug Reports](Bug-Reports)
- Backend automated tests: `backend/apps/documents/tests/`, `backend/apps/core/tests/`.
