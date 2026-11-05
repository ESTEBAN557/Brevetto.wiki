# Automated Testing Strategy

## 1. Purpose

This page defines the automated testing strategy for Brevetto. Its purpose is to improve software quality, detect regressions early, and verify that implemented functionalities behave according to their user stories and acceptance criteria.

The strategy establishes the types of automated tests to be used, their rationale, and the expected integration of testing into the development workflow.

## 2. Scope

Automated tests should cover the functionalities implemented in the current sprint and the components required to support them.

The strategy focuses on:

- Verifying individual units of business logic.
- Validating API behavior and data persistence.
- Testing interactions between application components.
- Covering successful and alternative execution flows.
- Detecting regressions when new changes are introduced.
- Integrating automated tests into the pull request workflow.

The final set of tests must match the user stories committed to the sprint and their corresponding acceptance criteria.

## 3. Testing Principles

The following principles guide the testing process:

1. **Requirements traceability:** Each automated test must be associated with a functionality, user story, or acceptance criterion.
2. **Happy path and alternative flows:** Every delivered functionality must have at least two automated tests: one for the expected successful flow and one for an alternative flow.
3. **Appropriate test levels:** The test type must match the behavior being verified.
4. **Isolation and repeatability:** Tests should produce consistent results and avoid depending on uncontrolled external services or data.
5. **Regression prevention:** Existing tests must continue to pass when changes are introduced.
6. **Complementary validation:** Automated tests complement manual testing; they do not replace manual acceptance testing or usability testing.

## 4. Automated Testing Strategy

The following table defines the proposed testing approach. Functional areas must be aligned with the user stories actually included in the Sprint 2 MVP.

| Functionality | Test Type | Justification |
|---|---|---|
| Document registration and upload | Unit and integration tests | Unit tests validate individual validation and processing rules. Integration tests verify that the API, persistence layer, and storage components work together. |
| Document metadata validation and updates | Unit and API tests | Unit tests verify validation rules and data transformations. API tests check successful requests, invalid input, and expected error responses. |
| Document classification, where implemented | Unit and integration tests | Unit tests validate application logic. Integration tests verify how the application handles classification results, including controlled responses from external services or mocks where applicable. |
| Document storage and retrieval | Integration tests | These tests verify that files can be stored and retrieved correctly and that relevant storage failures are handled appropriately. |
| Policy or document renewal, if included in the committed sprint scope | API and integration tests | These tests verify the expected renewal flow and an alternative scenario, such as invalid input or a rejected operation. |
| API error handling and input validation | Unit and API tests | These tests verify that invalid requests are rejected consistently and return appropriate error responses without corrupting data. |
| Frontend behavior for delivered functionalities | Frontend component or integration tests | These tests validate relevant user interactions, rendering states, and error handling. They complement backend tests by checking behavior in the user interface. |
| Critical workflows involving multiple components | Integration tests; end-to-end tests where feasible | These tests verify that the components cooperate correctly across a complete workflow. End-to-end testing should be used when the required environment and dependencies are available. |

**Scope note:** The table is a testing plan, not evidence that every listed test has already been implemented. Rows that do not correspond to committed Sprint 2 functionalities must be removed or marked as not applicable.

## 5. Test Types

### 5.1 Unit Tests

Unit tests verify a small, isolated piece of application logic.

They should be used for:

- Validation and transformation rules.
- Business logic.
- Model-level behavior where appropriate.
- Error conditions and boundary cases.

Unit tests should minimize dependencies on databases, storage services, and external APIs whenever practical.

### 5.2 API Tests

API tests verify application endpoints and their observable behavior.

They should cover:

- Valid requests and expected responses.
- Invalid or incomplete input.
- Appropriate HTTP status codes.
- Data validation and persistence.
- Error handling and relevant permission checks, where implemented.

### 5.3 Integration Tests

Integration tests verify interactions between components, such as the API, database, storage service, background tasks, and external-service adapters.

External dependencies should be controlled or mocked when necessary to keep tests repeatable and avoid relying on live third-party services.

### 5.4 Frontend Tests

Frontend tests should be added for the Sprint 2 functionalities delivered through the user interface.

They should verify the relevant user interactions, visible states, validation messages, and error scenarios. Frontend tests must be documented separately from backend tests so that their coverage can be assessed explicitly.

### 5.5 End-to-End Tests

End-to-end tests may be used for critical workflows when the frontend, backend, and required dependencies can be executed together in a stable test environment.

They are not a substitute for unit or integration tests. Their purpose is to validate selected complete workflows rather than every internal rule.

## 6. Minimum Test Coverage per Functionality

Every functionality delivered during the sprint must have at least two automated tests:

| Required Scenario | Description |
|---|---|
| Happy path | Verifies that the functionality works as expected when valid data and preconditions are provided. |
| Alternative flow | Verifies an alternative or unsuccessful scenario, such as invalid input, a missing resource, a rejected operation, or a handled dependency failure, as applicable. |

The alternative scenario must be meaningful for the functionality being tested. It should be derived from the user story, acceptance criteria, or documented expected behavior.

The team must verify that these tests exist and pass before considering the functionality adequately covered.

## 7. Relationship Between User Stories and Tests

Automated tests must be traceable to the requirements they validate.

The recommended relationship is:

**User Story → Acceptance Criteria → Test Case → Automated Test → Execution Result**

For each delivered functionality, the team should:

1. Identify the relevant user story and acceptance criteria.
2. Review the associated manual test cases.
3. Define automated tests for the happy path and at least one alternative flow.
4. Execute the tests and record their results.
5. Document any failures as defects when they represent behavior that does not meet the expected requirements.

Automated tests should verify the same intended behavior described in the acceptance criteria and manual test cases. They must not introduce unrelated requirements.

## 8. Test Execution Workflow

Automated tests should be executed locally during development and automatically for each pull request.

The expected workflow is:

1. A developer implements a change on a working branch.
2. The developer runs the relevant automated tests locally.
3. A pull request is opened against the target integration branch.
4. The continuous integration workflow executes the configured automated tests.
5. The workflow publishes or exposes the test results and coverage report.
6. The pull request must not be merged when required checks fail.
7. Failures must be investigated and resolved before merging.

The team should use GitHub Actions or the repository's configured continuous integration mechanism to implement this workflow.

## 9. Code Coverage

Code coverage must be measured and monitored as part of the automated testing process.

Coverage reports should be used to identify application code that lacks tests and to guide improvements to the test suite.

Coverage percentage alone does not demonstrate that the application is correct. The team must also verify that tests cover meaningful behavior, including alternative flows and error handling.

The measured coverage value, measurement method, and execution evidence must be documented on the **Automated Test Execution** page.

No coverage percentage is declared here because the value must come from an actual test run.

## 10. Static Analysis and Code Quality

Static analysis findings identified during previous development work should be reviewed and addressed as part of the Sprint 2 quality activities.

Ruff should be used according to the repository's existing configuration to detect applicable Python code-quality issues. Automatic fixes may be applied where appropriate, followed by a review of the changes and another analysis run.

The team should record:

- The tool and command used.
- The findings detected.
- The corrections applied.
- Any remaining issues and their status.

Static analysis complements automated testing; it does not replace it.

## 11. Responsibilities

| Responsibility | Expected Activity |
|---|---|
| Developers | Create and maintain automated tests for the functionalities they implement. |
| Code reviewers | Verify test relevance, requirement traceability, and handling of alternative flows. |
| Team | Maintain the test execution evidence, review coverage, and address failures. |
| Repository maintainers | Configure and maintain the required continuous integration checks and branch protection rules. |

Responsibilities may be shared according to the team's agreed workflow.

## 12. References

- Sprint 2 Master Document — Automated Software Testing requirements.
- Brevetto user stories and acceptance criteria.
- Associated manual test cases.
- Automated Test Execution — execution results and evidence.
- Repository configuration for automated tests, static analysis, and continuous integration.
