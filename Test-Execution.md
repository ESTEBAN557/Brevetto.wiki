[← Back to Sprint 1](Sprint-1)

# Test Execution

## Purpose

This page records the Sprint 1 test execution status and provides access to the detailed execution evidence generated in the repository.

Execution was performed against the Django backend using PostgreSQL and MinIO-compatible storage in Docker. External Gemini calls were mocked in automated tests.

The execution results documented here complement the [Test Case Design](Test-Case-Design) page and provide evidence for the execution of the test cases defined for Sprint 1.

## Execution Summary

| User Story | Test Cases       | Status                        | Result                                                                                                                   | Evidence                                            |
| ---------- | ---------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------- |
| US-001     | TC-001 to TC-003 | Passed                        | Registration number format, sequencing, uniqueness, persistence, and display verified.                                   | `docs/test-results/US-001_TEST-EXECUTION-REPORT.md` |
| US-002     | TC-004 to TC-008 | Passed                        | Supported uploads, validation failures, storage, persistence, and recovery verified.                                     | `docs/test-results/US-002_TEST-EXECUTION-REPORT.md` |
| US-004     | TC-014 to TC-018 | Passed with one blocked case  | Record creation and required-file validation passed; cancellation is not implemented.                                    | `docs/test-results/US-004_TEST-EXECUTION-REPORT.md` |
| US-005     | TC-019 to TC-024 | Passed with two blocked cases | Metadata capture, format validation, storage, and review passed; required fields and draft editing are not implemented.  | `docs/test-results/US-005_TEST-EXECUTION-REPORT.md` |
| US-006     | TC-025 to TC-030 | Passed                        | Registration actor, timestamp, association, display, preservation, and protection verified.                              | `docs/test-results/US-006_TEST-EXECUTION-REPORT.md` |
| US-007     | TC-031 to TC-039 | Passed with two blocked cases | Metadata update, validation, audit, integrity, and display passed; required fields and cancellation are not implemented. | `docs/test-results/US-007_TEST-EXECUTION-REPORT.md` |
| US-008     | TC-042 to TC-049 | Passed                        | Digital record creation, storage prefix, access, association, duplicate protection, and document registration verified.  | `docs/test-results/US-008_TEST-EXECUTION-REPORT.md` |
| US-009     | TC-048 to TC-053 | Passed                        | Extraction, classification, retry/failure behavior, source preservation, association, and status exposure verified.      | `docs/test-results/US-009_TEST-EXECUTION-REPORT.md` |

## Overall Execution Result

The executed automated tests produced no confirmed defects.

The Sprint 1 execution identified **five blocked product or specification gaps**. These are documented separately from confirmed defects because the corresponding behaviors are not implemented in the current scope.

The blocked cases are associated with:

* US-004: cancellation of a draft registration.
* US-005: required metadata fields.
* US-005: editing metadata before confirmation.
* US-007: required metadata fields.
* US-007: cancellation operation.

These gaps are tracked separately in [Bug Reports](Bug-Reports).

## Execution Evidence by User Story

### US-001 — Generate Registration Number

* **Status:** Passed.
* **Evidence:** `test_filing_sequence.py`, upload persistence tests, and document-detail API tests.
* **Verified:** `RAD-YYYYMMDD-XXXXXX` format, daily sequence, concurrent uniqueness, persistence, and display.

### US-002 — Upload Digital Document

* **Status:** Passed.
* **Evidence:** `test_upload_api.py`.
* **Verified:** PDF/PNG/JPEG acceptance, unsupported-format rejection, oversized-file rejection, storage, persistence, and recovery after a rejected upload.

### US-004 — Create Document Record

* **Status:** Passed with AC-020 blocked.
* **Evidence:** `test_upload_api.py`, `test_models.py`, and `test_filing_sequence.py`.
* **Verified:** Document record creation and required-file validation.
* **Blocked behavior:** There is no draft-registration state or cancellation endpoint.

### US-005 — Capture Document Metadata

* **Status:** Passed with AC-022/023 and AC-028 blocked.
* **Evidence:** Upload metadata, invalid-date, and document-detail tests.
* **Verified:** Metadata capture, format validation, storage, and review.
* **Blocked behavior:** Current metadata fields are optional and editing before confirmation is not implemented.

### US-006 — Record Registration Information

* **Status:** Passed.
* **Evidence:** Upload, document-query, batch-upload, and metadata-protection tests.
* **Verified:** Authenticated user, timestamps, persistence, display, preservation, and read-only registration fields.

### US-007 — Update Document Metadata

* **Status:** Passed with AC-038 and AC-044 blocked.
* **Evidence:** `test_documents_api.py::TestMetadataUpdate`.
* **Verified:** Single and multi-field updates, invalid-date rejection, audit before/after values, record integrity, and subsequent detail display.
* **Blocked behavior:** No required metadata field or cancellation operation exists in the current contract.

### US-008 — Create Contract Folder

* **Status:** Passed.
* **Evidence:** Core contract API/model tests and document upload tests.
* **Verified:** Contract creation provisions a `DigitalRecord` and storage marker, exposes the folder, prevents duplicate records through the one-to-one relationship, and stores documents under the contract prefix.

### US-009 — Process Document Content

* **Status:** Passed.
* **Evidence:** `test_tasks.py` and document-detail API tests.
* **Verified:** Source reading, extraction, classification, `PROCESANDO`/`PROCESADO`/`FALLIDO` states, retry handling, audit logging, source preservation, association, and API visibility.

## Traceability

Test execution follows the traceability model established in the test design:

```mermaid
flowchart LR
    HU[User Story] --> AC[Acceptance Criteria]
    AC --> TC[Test Case]
    TC --> EX[Execution Result]
    EX --> BUG[Bug / Unexpected Behavior]
```

Each execution result can therefore be traced back to the user story and acceptance criteria it validates.

When execution identifies an unexpected behavior that represents a defect, the issue is reported in the project management tool and linked to the corresponding test case.

Blocked cases are recorded separately because they depend on functionality that is not implemented in the current scope.

## Reproducible Commands

The following commands were used for the story-level executions:

```powershell
docker compose exec -T backend pytest apps/documents/tests/test_filing_sequence.py apps/documents/tests/test_upload_api.py apps/documents/tests/test_documents_api.py -q

docker compose exec -T backend pytest apps/documents/tests/test_tasks.py apps/documents/tests/test_documents_api.py -q

docker compose exec -T backend pytest apps/core/tests/test_api.py apps/core/tests/test_models.py apps/documents/tests/test_upload_api.py -q
```

The complete per-story commands and their outputs are preserved in the corresponding execution reports under `docs/test-results/`.

## Execution Status Definitions

| Status      | Meaning                                                                                                                  |
| ----------- | ------------------------------------------------------------------------------------------------------------------------ |
| **Passed**  | The observed result matches the expected result defined by the test case.                                                |
| **Failed**  | The observed result contradicts the expected result and requires investigation and, when applicable, a defect report.    |
| **Blocked** | The test case cannot be fully executed because it depends on functionality that is not implemented in the current scope. |

A blocked case is not considered a failed test unless the implemented behavior contradicts the expected behavior.

## Limitations

* The execution is primarily API, service, model, storage, and task-level. It is not a complete browser E2E execution.
* Frontend confirmation behavior is documented where it exists, but dedicated browser automation is outside these pytest reports.
* External Gemini behavior is mocked; the execution does not validate live external Gemini calls.
* The backlog reuses TC-048 and TC-049 between US-008 and US-009; story-qualified IDs are used for traceability.

## References

* [Test Case Design](Test-Case-Design)
* [Bug Reports](Bug-Reports)
* Sprint 1 execution reports: `docs/test-results/US-XXX_TEST-EXECUTION-REPORT.md`
* Backend automated tests: `backend/apps/*/tests/`
