[← Back to Sprint 1](Sprint-1)

# Bug Reports

## Purpose

This page records defects and unexpected behaviors identified during Sprint 1 test execution.

Each confirmed defect must be traceable to the test case that identified it and, consequently, to the corresponding user story and acceptance criterion.

Product gaps, specification gaps, and scope limitations are documented separately when they do not represent a confirmed defect in the implemented behavior.

## Bug Traceability

| Bug ID | Test Case | User Story | Acceptance Criterion | Status                |
| ------ | --------- | ---------- | -------------------- | --------------------- |
| —      | —         | —          | —                    | No defects identified |

## Defect Assessment

The Sprint 1 automated execution did not produce any failed test result. The implemented behaviors covered by the executed cases matched their expected results.

Therefore, no confirmed defects were identified during the Sprint 1 test execution.

The following items were identified as product gaps, specification gaps, or UX/API limitations. They are not classified as confirmed defects because no implemented behavior contradicted an executable requirement.

| Gap ID  | Related Stories        | Affected Criteria      | Observation                                                                                                                                      | Classification    |
| ------- | ---------------------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------- |
| GAP-001 | US-004                 | AC-020                 | Registration cancellation and draft state are not implemented.                                                                                   | Product gap       |
| GAP-002 | US-005, US-007         | AC-022, AC-023, AC-038 | Metadata fields are optional in the current API contract, so required-field rejection cannot be executed.                                        | Specification gap |
| GAP-003 | US-005                 | AC-028                 | Editing metadata before registration confirmation is not implemented because there is no draft flow.                                             | Product gap       |
| GAP-004 | US-007                 | AC-044                 | Cancellation of an unsaved metadata update is not implemented.                                                                                   | Product gap       |
| GAP-005 | US-002, US-007, US-008 | AC-009, AC-040, AC-052 | Some confirmations are represented by HTTP responses or frontend alerts; dedicated API confirmation-message fields are not part of the contract. | UX/API gap        |

These gaps are documented in the corresponding execution reports and should be considered follow-up items for the backlog where the related behavior remains required.

## Defect Classification

A test result is treated as a confirmed defect when the implemented behavior contradicts the expected behavior defined by an executable acceptance criterion.

The following distinction is used:

| Classification        | Meaning                                                                                                                                                |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Defect**            | Implemented behavior contradicts the expected result of an executable requirement.                                                                     |
| **Product gap**       | Required product behavior is not implemented in the current scope.                                                                                     |
| **Specification gap** | The current implementation contract does not define or support the behavior required by the corresponding criterion.                                   |
| **UX/API gap**        | The expected interaction or response representation differs from the current API or frontend contract without producing a confirmed functional defect. |

This classification prevents unimplemented functionality from being reported as a failed implementation when the corresponding behavior cannot currently be executed or verified.

## Bug Report Template

### BUG-XXX — [Short Bug Description]

| Field                    | Value                                     |
| ------------------------ | ----------------------------------------- |
| **Bug ID**               | BUG-XXX                                   |
| **Related Test Case**    | TC-XXX                                    |
| **User Story**           | US-XXX                                    |
| **Acceptance Criterion** | AC-XXX                                    |
| **Severity**             | To be assessed when a defect is confirmed |
| **Priority**             | To be assessed when a defect is confirmed |
| **Status**               | Open                                      |
| **Reported By**          | Quality team                              |
| **Reported Date**        | Date of confirmed defect                  |

### Description

Describe the unexpected behavior observed during test execution.

### Preconditions

List the conditions required to reproduce the issue.

### Steps to Reproduce

1. Step one.
2. Step two.
3. Step three.

### Expected Result

Describe the behavior defined by the corresponding acceptance criterion.

### Actual Result

Describe the behavior actually observed during execution.

### Evidence

Attach or reference the evidence collected during test execution.

### Resolution

Document the implemented correction once the bug has been resolved.

### Verification

Document the test execution performed to verify the correction.

## Current Bug Status

**Status:** No open defects.

The Sprint 1 test evidence contains no failed execution requiring a BUG report.

The gap register above should be used to identify follow-up backlog items where product behavior is still required.

New bug reports must be added when an implemented behavior produces an unexpected result that contradicts an executable requirement. Each bug must include references to the corresponding test case and acceptance criterion.

