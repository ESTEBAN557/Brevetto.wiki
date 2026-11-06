[← Back to Sprint 2](Sprint-2)

# Automated Test Execution

## 1. Purpose

This page documents the execution and results of the automated software tests implemented for Brevetto, including the Sprint 2 stories (US-010 to US-017). It records the test execution, code coverage, and static analysis results, and documents the integration of automated quality checks into the development workflow.

The results recorded on this page reflect actual executions performed on **2026-11-04** and are reproducible with the commands below.

## 2. Execution Environment

| Component | Configuration |
|---|---|
| Backend framework | Django 5.2.19 |
| Language | Python 3.12 |
| Testing framework | pytest 8.4.2 |
| Django testing integration | pytest-django 4.11.1 |
| Coverage tool | pytest-cov |
| Static analysis | Ruff 0.8.6 |
| Database | PostgreSQL 16 (Docker service `db`) |
| Object storage | Django in-memory storage during tests (isolated per test) |
| AI service | Mocked (`google-genai` 1.75.0 installed; no live calls) |

## 3. Test Execution Procedure

### 3.1. Start the database and install dependencies

```powershell
# From the repository root
docker compose up -d db

# From backend/
pip install -r requirements-dev.txt
```

### 3.2. Execute the automated tests

```powershell
# From backend/ (PostgreSQL reachable on localhost:5432)
pytest -q
```

### 3.3. Static code analysis

```powershell
ruff check .
ruff format --check .
```

## 4. Automated Test Execution Results

Full backend suite executed on 2026-11-04:

```text
........................................................................ [ 29%]
........................................................................ [ 58%]
........................................................................ [ 87%]
................s..............                                          [100%]
246 passed, 1 skipped, 1 warning in 77.77s (0:01:17)
```

| Test Suite / Module | Tests Executed | Passed | Failed | Skipped | Execution Status |
|---|---:|---:|---:|---:|---|
| Backend automated tests (`apps/`) | 247 | 246 | 0 | 1 | Passed |
| Frontend automated tests | — | — | — | — | Not applicable (no automated frontend test suite yet; verified via lint + typecheck + build) |
| Integration tests (live Gemini) | 1 | 0 | 0 | 1 | Skipped (requires `BREVETTO_RUN_INTEGRATION=1`) |

**Execution status definitions:**

- **Passed:** All tests in the corresponding suite completed successfully.
- **Failed:** At least one test produced an unexpected result.
- **Skipped:** Tests were intentionally excluded from execution.
- **Not applicable:** The test category is not implemented or is outside the current scope.

The single skipped test is the live-integration test against Google Gemini (`test_gemini_integration.py`), intentionally skipped to avoid consuming live API quota. The rest of the suite runs with Gemini mocked.

### Sprint 2 story coverage (focused runs)

```text
# US-010 and US-012 (AI pipeline: extraction + classification)
apps/documents/tests/test_tasks.py                      26 passed in 8.04s

# US-011 (multiple-document batch)
apps/documents/tests/test_upload_api.py::TestBatchUpload  4 passed in 3.58s
```

Per-case detail is reported on [Test Execution - Sprint 2](Test-Execution-Sprint-2).

## 5. Test Coverage

Coverage measured with `pytest --cov=apps --cov-report=term-missing` on 2026-11-04.

| Metric | Result |
|---|---|
| Total code coverage (`apps/`) | **96%** (4431 statements, 195 missing) |
| Coverage report generated | Yes (`term-missing`) |
| Coverage gaps identified | Mostly defensive branches and error paths; see per-module table below |

### Coverage of the Sprint 2 implementation modules

| Module | Statements | Missing | Coverage |
|---|---:|---:|---:|
| `apps/documents/tasks.py` (US-010/US-012 pipeline) | 73 | 0 | **100%** |
| `apps/documents/services/ai_extraction.py` (US-010 extraction) | 98 | 1 | **99%** |
| `apps/documents/services/classification.py` (US-012 analysis) | 77 | 3 | **96%** |
| `apps/documents/services/ingestion.py` (US-011 batch) | 64 | 4 | **94%** |

A high coverage percentage does not guarantee correctness on its own; coverage is reviewed together with the test results and the happy-path / alternative-flow design on [Test Case Design - Sprint 2](Test-Case-Design-Sprint-2).

## 6. Static Analysis Results

Ruff (linting + formatting) executed on 2026-11-04 over `apps/` and `config/`.

| Activity | Result |
|---|---|
| Ruff lint (`ruff check .`) | **All checks passed** — 0 findings |
| Ruff format (`ruff format --check .`) | **85 files already formatted** — 0 changes required |
| Previous findings reviewed | The Sprint 1 formatting pass (`ruff format` over 51 backend files) and the date-dependent test fix are already applied; no new findings in Sprint 2 |
| Remaining issues | None detected |

The Ruff rule set (`E`, `W`, `F`, `I`, `UP`, `B`, `SIM`) and configuration are defined in `backend/pyproject.toml`.

## 7. Continuous Integration

Automated tests run on every Pull Request targeting `main` through GitHub Actions, defined in `.github/workflows/ci.yml`.

The pipeline runs these jobs:

1. **frontend** — `npm ci`, `npm run lint`, `npm run typecheck`, `npm run build`.
2. **backend** — provisions PostgreSQL 16, Redis 7, and MinIO service containers, runs `python manage.py check`, then `pytest -q`.
3. **infra** — `docker compose config` validation.
4. **security** — `pip-audit` on backend dependencies and `npm audit --audit-level=high` on the frontend.

### 7.1. Pull Request quality requirements

| Check | Expected Behavior |
|---|---|
| Automated tests | Must complete successfully (`pytest -q`) |
| Django system checks | `manage.py check` must pass |
| Frontend lint / typecheck / build | Must pass |
| Infrastructure | `docker compose config` must be valid |
| Dependency security | `pip-audit` and `npm audit` must not report high-severity issues |

### 7.2. Pipeline evidence

| Evidence | Reference |
|---|---|
| GitHub Actions workflow configuration | `.github/workflows/ci.yml` |
| Backend test job | Job `backend`: PostgreSQL + Redis + MinIO service containers, `pytest -q` |
| Security audit job | Job `security`: `pip-audit` + `npm audit` |
| Local reproduction | `docker compose up -d db` then `pytest -q` from `backend/` |

> Ruff and mypy currently run locally before each Pull Request. Their addition to the CI workflow is tracked as a pending item in [Continuous Integration](Continuous-Integration) and [Static Code Analysis](Static-Code-Analysis).

## 8. Failed Tests and Defect Tracking

No failures were observed in the 2026-11-04 execution.

| Test / Functionality | Failure Description | Related Issue | Resolution | Status |
|---|---|---|---|---|
| — | No failures | — | — | No defects |

For reference, two quality issues detected earlier in the project were already resolved before Sprint 2 (recorded in the repository `CHANGELOG.md`):

- A Gemini authentication error (HTTP 401/403) no longer exhausts three retries; it now routes the document immediately to `REQUIERE_REVISION`.
- `test_filters.py::test_end_date_range_and_expiring_contracts` was fixed so it no longer compares a fixed test date against a "today"-relative value.

## 9. Execution Evidence

The following evidence supports this execution:

- Terminal output of the full suite: `246 passed, 1 skipped in 77.77s`.
- Focused story runs: `test_tasks.py` (26 passed) and `TestBatchUpload` (4 passed).
- Coverage report (`--cov=apps --cov-report=term-missing`): 96% total.
- Ruff output: `All checks passed!` and `85 files already formatted`.
- CI workflow: `.github/workflows/ci.yml`.

## 10. Traceability

Automated test execution remains consistent with the requirements documented in the project:

**User Story → Acceptance Criteria → Test Case → Automated Test → Execution Result**

Each delivered functionality has at least two automated tests: one for the happy path and one for an alternative flow. The mapping for Sprint 2 is documented on [Test Case Design - Sprint 2](Test-Case-Design-Sprint-2).

## 11. References

- [Automated Testing Strategy](Automated-Testing-Strategy)
- [Test Case Design - Sprint 2](Test-Case-Design-Sprint-2)
- [Test Execution - Sprint 2](Test-Execution-Sprint-2)
- [Continuous Integration](Continuous-Integration)
- [Static Code Analysis](Static-Code-Analysis)
- [pytest Documentation](https://docs.pytest.org/)
- [pytest-cov Documentation](https://pytest-cov.readthedocs.io/)
- [Ruff Documentation](https://docs.astral.sh/ruff/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
