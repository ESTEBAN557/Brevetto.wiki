[← Back to Sprint 3](Sprint-3)

# Test Execution - Sprint 3

## Purpose

This page records the available execution evidence for the Sprint 3 acceptance tests described in [Test Case Design - Sprint 3](Test-Case-Design-Sprint-3).

The acceptance-test source file contains 41 executable test methods for TC-086–TC-098 and TC-103–TC-130. The test design also includes four pending printing cases, TC-099–TC-102, for US-021. This page distinguishes between:

- **Implemented:** the test method exists in the repository.
- **Passed:** a preserved pytest or CI result confirms that the test completed successfully.
- **Pending evidence:** the test exists, but no execution output or CI run identifier is preserved in the available repository documentation.

This distinction prevents the existence of a test method from being presented as proof that the test passed.

---

## 1. Test suite under review

| Field | Value |
|---|---|
| Test file | `backend/apps/documents/tests/test_sprint3_acceptance.py` |
| User stories | US-018, US-019, US-020, US-021, US-022, US-023, US-024, US-025, US-026, US-027 |
| Designed test identifiers | TC-086–TC-130 |
| Executable test identifiers | TC-086–TC-098 and TC-103–TC-130 |
| Executable test methods | 41 |
| Pending dedicated methods | TC-099–TC-102 for US-021 |
| External AI calls | Not used; Gemini behavior is mocked or bypassed in these acceptance cases |
| Test level | Django API, model, service, storage, and asynchronous-dispatch boundary |
| Browser tests | Complementary Playwright suite in `e2e/tests/brevetto.spec.ts` |

The four numeric identifiers TC-099–TC-102 are designed cases for US-021. They are not marked as failed because no dedicated executable methods exist for them yet.

---

## 2. Intended execution environment

The repository documents the following test environment:

| Field | Intended value |
|---|---|
| Backend | Django 5.2 on Python 3.12 |
| Test runner | pytest with pytest-django |
| Database | PostgreSQL 16, normally provided by the Docker `db` service |
| Storage | Isolated Django test storage, not a production bucket |
| Task dispatch | Celery dispatch mocked or captured when the case verifies queueing |
| AI service | No live Gemini call in the acceptance suite |
| Test data | Fictitious clients, contracts, sample PDFs, and controlled audit timestamps |

The exact installed package versions should be captured from the environment when the final execution is performed.

---

## 3. Intended command

From the `backend` directory, the focused acceptance suite can be executed with:

```powershell
python -m pytest apps/documents/tests/test_sprint3_acceptance.py -q
```

The project CI workflow also runs the backend suite with the non-integration marker, coverage reporting, and a minimum coverage threshold. The CI workflow does not execute the Playwright browser suite.

---

## 4. Inventory by user story

The following table reports the evidence currently available in the repository. Because no preserved pytest output or CI run identifier was found for this Sprint 3 acceptance file, the status is intentionally **Implemented — execution evidence pending** rather than **Passed**. US-021 is listed separately because its four designed cases do not yet have executable methods.

| User story | Test cases | Methods | Current evidence status |
|---|---|---:|---|
| US-018 — Search Contract Records | TC-086–TC-090 | 5 | Implemented — execution evidence pending |
| US-019 — View Document | TC-091–TC-094 | 4 | Implemented — execution evidence pending |
| US-020 — Download Document | TC-095–TC-098 | 4 | Implemented — execution evidence pending |
| US-021 — Print Document | TC-099–TC-102 | 0 executable / 4 designed | Designed — executable methods pending |
| US-022 — Filter Documents by Type | TC-103–TC-107 | 5 | Implemented — execution evidence pending |
| US-023 — View Audit History | TC-108–TC-112 | 5 | Implemented — execution evidence pending |
| US-024 — View Record Audit History | TC-113–TC-117 | 5 | Implemented — execution evidence pending |
| US-025 — Record Document Actions | TC-118–TC-122 | 5 | Implemented — execution evidence pending |
| US-026 — Submit Digital Document | TC-123–TC-126 | 4 | Implemented — execution evidence pending |
| US-027 — Associate Document with Contract | TC-127–TC-130 | 4 | Implemented — execution evidence pending |
| **Total** | **45 designed cases** | **41 executable methods** | **4 methods pending for US-021** |

---

## 5. Per-case execution status

All rows below have an implementation in `test_sprint3_acceptance.py`. They should be changed to **Passed**, **Failed**, or **Blocked** only after a pytest output or CI execution link is attached to this page.

| Test case range | Scenario group | Current status |
|---|---|---|
| TC-086–TC-090 | Search by contract, client, identification, address, empty results, and record access | Implemented — evidence pending |
| TC-091–TC-094 | Document listing, viewing, preservation, and unavailable file | Implemented — evidence pending |
| TC-095–TC-098 | Download URL, byte preservation, unavailable file, and record preservation | Implemented — evidence pending |
| TC-099–TC-102 | Print option, print output, unavailable file, and preservation of stored document | Designed — executable methods pending |
| TC-103–TC-107 | Type listing, filtering, filter removal, empty type, and record association | Implemented — evidence pending |
| TC-108–TC-112 | Document audit history | Implemented — evidence pending |
| TC-113–TC-117 | Contract-record audit history | Implemented — evidence pending |
| TC-118–TC-122 | Action recording, actor, timestamp, changes, and IP | Implemented — evidence pending |
| TC-123–TC-126 | Valid and invalid public submission, receipt, and queue dispatch | Implemented — evidence pending |
| TC-127–TC-130 | Contract association, unknown contract, receipt, and record availability | Implemented — evidence pending |

The exact test-method mapping is available on [Test Case Design - Sprint 3](Test-Case-Design-Sprint-3).

---

## 6. Execution evidence currently available

The repository provides the following evidence:

- `test_sprint3_acceptance.py` contains 41 executable acceptance-test methods.
- The Sprint 3 test design contains 45 cases, including the four US-021 printing cases.
- The methods that exist are grouped by user story and named with the TC identifier.
- `CHANGELOG.md` records the 41 executable-test inventory and the related Sprint 3 implementation.
- The CI workflow is configured to run the backend non-integration suite with quality checks and a coverage threshold.
- Separate tests exist for staff requests and Playwright browser behavior.

The repository does **not** currently contain a Sprint 3 pytest transcript with the execution date, duration, number of passed tests, failures, skips, or a CI run URL. Therefore, this page does not claim that the 41 executable cases passed, and it records the four US-021 cases as pending implementation.

During the documentation update, a focused local execution was attempted with:

```powershell
..\.venv\Scripts\python.exe -m pytest apps/documents/tests/test_sprint3_acceptance.py -q
```

The command did not produce a pytest summary within the available 180-second execution window. This result is recorded as an incomplete validation attempt, not as a test failure or a passing execution. A final report should be updated after the PostgreSQL service and test environment are confirmed available.

---

## 7. Results that must be recorded after execution

After a successful execution, replace the pending statuses with the actual result and add a block similar to:

```text
Execution date: YYYY-MM-DD
Command: python -m pytest apps/documents/tests/test_sprint3_acceptance.py -q
Result: 41 executable cases run; report the actual passed, failed, and skipped counts. TC-099–TC-102 require separate executable methods before they can be run.
Duration: <duration>
Environment: Python <version>, Django <version>, PostgreSQL <version>
Evidence: <CI run URL or attached terminal output>
```

If a test fails, record the test identifier, failure message, affected story, defect reference, and retest result. If a test is skipped or blocked, state the dependency that caused it.

---

## 8. Coverage limits and complementary evidence

- The acceptance suite verifies API, service, model, storage, and queue-dispatch behavior. It does not prove every browser interaction.
- The test storage is isolated and does not validate production S3/MinIO credentials, Caddy proxying, or persistent cloud storage.
- Public submission tests verify Celery dispatch, not the complete worker execution and later AI processing.
- The acceptance tests do not call the live Gemini API.
- Individual download cases do not replace the separate ZIP export tests.
- The Playwright suite is complementary and is not included in the count of 45 designed cases or 41 executable acceptance methods.
- TC-099–TC-102 are designed cases pending executable test implementation; they are not failed cases.

---

## 9. Overall status

> **Sprint 3 acceptance-test design:** complete for 45 cases.
>
> **Sprint 3 acceptance-test implementation:** complete for 41 cases. The four US-021 printing methods remain pending.
>
> **Sprint 3 acceptance-test execution evidence:** pending. No preserved pytest transcript or CI run identifier was available when this page was created.
>
> **Final pass/fail conclusion:** cannot be asserted for the 41 executable cases until the focused suite is executed successfully and its output is attached to this page. US-021 cannot be reported as passed until TC-099–TC-102 have executable methods.

---

## References

- [Test Case Design - Sprint 3](Test-Case-Design-Sprint-3)
- [Sprint 3 MVP](Sprint-3-MVP)
- [Sprint 3](Sprint-3)
- Backend acceptance tests: `backend/apps/documents/tests/test_sprint3_acceptance.py`
- CI workflow: `.github/workflows/ci.yml`
- `CHANGELOG.md`
- Complementary browser tests: `e2e/tests/brevetto.spec.ts`
