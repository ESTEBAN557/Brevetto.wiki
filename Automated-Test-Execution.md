# Automated Test Execution

## 1. Purpose

This page documents the execution and results of the automated software tests implemented for Brevetto during Sprint 2.

It provides a record of test execution, identifies failures or unexpected behavior, tracks code coverage, and documents the integration of automated quality checks into the development workflow.

The results recorded on this page must reflect actual executions and verifiable evidence.

## 2. Execution Environment

The automated tests must be executed in a consistent development environment.

| Component | Configuration |
|---|---|
| Backend framework | Django |
| Testing framework | pytest |
| Django testing integration | pytest-django |
| Static analysis | Ruff |
| Database | PostgreSQL |
| Test execution environment | Project development environment |

> Update this table if the actual testing environment or tools change.

## 3. Test Execution Procedure

### 3.1. Install Dependencies

Install the project dependencies before executing the tests.

```bash
pip install -r requirements.txt
```

### 3.2. Execute Automated Tests

Run the complete automated test suite using:

```bash
pytest
```

To obtain a more detailed execution report:

```bash
pytest -v
```

To execute a specific test module:

```bash
pytest path/to/test_file.py -v
```

### 3.3. Static Code Analysis

Run Ruff to identify code quality and style issues:

```bash
ruff check .
```

To automatically fix supported issues:

```bash
ruff check --fix .
```

Review the remaining findings and address them manually when necessary.

## 4. Automated Test Execution Results

Record the results of each execution in the following table.

| Test Suite / Module | Tests Executed | Passed | Failed | Skipped | Execution Status |
|---|---:|---:|---:|---:|---|
| Backend automated tests | Pending | Pending | Pending | Pending | Pending |
| Frontend automated tests | Pending | Pending | Pending | Pending | Pending |
| Integration tests | Pending | Pending | Pending | Pending | Pending |
| End-to-end tests | Pending | Pending | Pending | Pending | Pending |

**Execution status definitions:**

- **Passed:** All tests in the corresponding suite completed successfully.
- **Failed:** At least one test produced an unexpected result.
- **Skipped:** Tests were intentionally excluded from execution.
- **Pending:** Execution or result verification has not been completed.
- **Not applicable:** The test category is not implemented or is outside the current scope.

Only include test categories that exist in the project. Do not report unimplemented test suites as executed.

## 5. Test Coverage

Code coverage must be monitored to evaluate how much of the application code is exercised by the automated tests.

If coverage reporting is configured, execute:

```bash
pytest --cov
```

To generate a detailed terminal report:

```bash
pytest --cov --cov-report=term-missing
```

Record the verified results below.

| Metric | Result |
|---|---|
| Total code coverage | Pending measurement |
| Coverage report generated | Pending verification |
| Coverage gaps identified | Pending review |

Coverage should be reviewed alongside test results. A high coverage percentage does not necessarily guarantee that the application behaves correctly.

## 6. Static Analysis Results

Ruff is used to identify code quality issues and enforce consistent Python coding practices.

The Sprint 2 quality activities include reviewing and addressing the findings identified during Sprint 1.

| Activity | Result |
|---|---|
| Ruff analysis executed | Pending verification |
| Previous findings reviewed | Pending verification |
| Automatically fixable issues addressed | Pending verification |
| Remaining issues reviewed | Pending verification |

Record the number of findings before and after remediation when the corresponding reports are available.

## 7. Continuous Integration

Automated tests should run on every Pull Request to ensure that changes do not introduce regressions.

The expected workflow is:

1. A developer opens or updates a Pull Request.
2. The continuous integration pipeline starts automatically.
3. Project dependencies are installed.
4. Automated tests are executed.
5. Static analysis checks are performed.
6. Test and quality results are reported.
7. The Pull Request can be merged only when the required checks pass.

### 7.1. Pull Request Quality Requirements

| Check | Expected Behavior |
|---|---|
| Automated tests | Must complete successfully |
| Static analysis | Must satisfy the configured quality checks |
| Test coverage | Must be measured and reported |
| Merge protection | Failed required checks must block merging |

### 7.2. Pipeline Evidence

| Evidence | Reference |
|---|---|
| GitHub Actions workflow configuration | Pending |
| Successful workflow execution | Pending |
| Failed workflow execution, if applicable | Pending |
| Pull Request branch protection configuration | Pending |
| Coverage report | Pending |

Add links to the corresponding GitHub Actions runs, workflow files, Pull Requests, or reports when available.

## 8. Failed Tests and Defect Tracking

Every unexpected test result must be reviewed and documented.

When a test fails:

1. Identify the affected functionality.
2. Analyze the failure and determine its cause.
3. Create or update the corresponding bug in the project backlog when a defect is confirmed.
4. Implement the required correction.
5. Re-execute the affected test.
6. Run the complete automated test suite to check for regressions.

| Test / Functionality | Failure Description | Related Issue | Resolution | Status |
|---|---|---|---|---|
| Pending | Pending | Pending | Pending | Pending |

If no failures are found, record that result after completing the execution.

## 9. Execution Evidence

The following evidence should be attached or linked to demonstrate the implementation and execution of automated software testing:

- Terminal output showing automated test execution.
- Test execution summary.
- Code coverage report.
- Ruff analysis results.
- GitHub Actions workflow execution.
- Pull Request checks and merge protection configuration.
- Relevant bug reports and their resolution, if applicable.

Evidence should be traceable to the corresponding test execution or repository activity.

## 10. Traceability

Automated test execution must remain consistent with the requirements documented in the project.

The expected traceability relationship is:

**User Story → Acceptance Criteria → Manual Test Case → Automated Test → Execution Result**

Each delivered functionality must have at least two automated tests:

- One covering the happy path.
- One covering an alternative flow.

Automated tests complement manual testing; they do not replace the evaluation of usability and other human-centered aspects of the application.

## 11. References

- [Automated Testing Strategy](Automated-Testing-Strategy)
- [GitHub Repository](https://github.com/)
- [pytest Documentation](https://docs.pytest.org/)
- [pytest-cov Documentation](https://pytest-cov.readthedocs.io/)
- [Ruff Documentation](https://docs.astral.sh/ruff/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)