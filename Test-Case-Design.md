[← Back to Sprint 1](Sprint-1)

# Test Case Design

## Purpose

This page provides the Sprint 1 test design overview and its traceability structure.

The detailed test cases are stored in the repository under `docs/test-cases/US-XXX_TEST-CASES.md`. Each test case is associated with one or more acceptance criteria and provides a reference to its executable test evidence.

The purpose of this page is to provide a reproducible connection between Sprint 1 user stories, acceptance criteria, test cases, execution results, and reported defects.

## Sprint 1 Test Coverage

The following user stories were included in the Sprint 1 test design:

| User Story | Description                     | Designed Cases   | Detailed Specification                 |
| ---------- | ------------------------------- | ---------------- | -------------------------------------- |
| US-001     | Generate Registration Number    | TC-001 to TC-003 | `docs/test-cases/US-001_TEST-CASES.md` |
| US-002     | Upload Digital Document         | TC-004 to TC-008 | `docs/test-cases/US-002_TEST-CASES.md` |
| US-004     | Create Document Record          | TC-014 to TC-018 | `docs/test-cases/US-004_TEST-CASES.md` |
| US-005     | Capture Document Metadata       | TC-019 to TC-024 | `docs/test-cases/US-005_TEST-CASES.md` |
| US-006     | Record Registration Information | TC-025 to TC-030 | `docs/test-cases/US-006_TEST-CASES.md` |
| US-007     | Update Document Metadata        | TC-031 to TC-039 | `docs/test-cases/US-007_TEST-CASES.md` |
| US-008     | Create Contract Folder          | TC-042 to TC-049 | `docs/test-cases/US-008_TEST-CASES.md` |
| US-009     | Process Document Content        | TC-048 to TC-053 | `docs/test-cases/US-009_TEST-CASES.md` |

### Test Design Totals

| Metric                      | Value                                     |
| --------------------------- | ----------------------------------------- |
| User stories covered        | 8                                         |
| Test case assignments       | 48                                        |
| Acceptance criteria covered | AC-001 to AC-058 for the selected stories |
| Flow types                  | Happy path and alternative flow           |
| Primary automation          | pytest / pytest-django                    |
| External AI behavior        | Mocked; no network calls in tests         |

The total of 48 represents test case assignments across the selected user stories. Because some test case identifiers are reused between user stories, the assignment count should not be interpreted as 48 globally unique test case IDs.

## Test Case Design Criteria

The test cases were designed from the acceptance criteria defined for each user story and were anchored to the implemented API, task, storage, and persistence boundaries.

For each user story, the test design considers:

* The expected successful flow (*happy path*).
* At least one alternative flow.
* The relationship between the user story, acceptance criteria, and test cases.
* Validation failures and data-preservation behavior where applicable.
* Persistence, API response, audit, storage, and asynchronous-task evidence where applicable.

The test cases are intended to validate the requirements and acceptance criteria of the corresponding user stories rather than unrelated system behavior.

## Traceability

The Sprint 1 traceability model follows the relationship below:

```mermaid
flowchart LR
    HU[User Story] --> AC[Acceptance Criteria]
    AC --> TC[Test Case]
    TC --> EX[Execution Result]
    EX --> BUG[Bug / Unexpected Behavior]
```

Each test case must be traceable to the user story and acceptance criteria it validates. When execution identifies an unexpected behavior or defect, the corresponding result must be linked to the reported bug in the project management tool.

This structure provides the logical connection required between:

* User Story
* Acceptance Criteria
* Test Case
* Test Execution
* Bug or Unexpected Behavior, when applicable

Detailed execution evidence is maintained separately under `docs/test-results/`.

## Identifier Note

The current backlog reuses `TC-048` and `TC-049` between US-008 and US-009.

The detailed specifications preserve the identifiers supplied by each user story to maintain traceability with the existing backlog. Therefore, the effective identification of a test case is the combination of its User Story and Test Case ID.

A future backlog cleanup should assign globally unique test case identifiers if required.

## Detailed Test Cases

The complete test case specifications are maintained in the repository:

* `docs/test-cases/US-001_TEST-CASES.md`
* `docs/test-cases/US-002_TEST-CASES.md`
* `docs/test-cases/US-004_TEST-CASES.md`
* `docs/test-cases/US-005_TEST-CASES.md`
* `docs/test-cases/US-006_TEST-CASES.md`
* `docs/test-cases/US-007_TEST-CASES.md`
* `docs/test-cases/US-008_TEST-CASES.md`
* `docs/test-cases/US-009_TEST-CASES.md`

## Test Execution

Test execution results and evidence are maintained separately from the test design.

Execution reports are stored under:

`docs/test-results/US-XXX_TEST-EXECUTION-REPORT.md`

These reports provide the evidence required to demonstrate that the designed test cases were executed and document the resulting behavior.

When a test execution identifies an unexpected behavior, the corresponding defect must be reported as a bug in the project management tool.

## References

* Product backlog: GitHub Project 1.
* Sprint 1 execution reports: `docs/test-results/US-XXX_TEST-EXECUTION-REPORT.md`.
* Backend automated tests: `backend/apps/*/tests/`.
* Sprint 1 test requirements and evaluation criteria.