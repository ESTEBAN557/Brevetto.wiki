[← Back to Sprint 2](Sprint-2)

# Sprint 2 MVP

## Purpose

This page presents the Sprint 2 MVP (second Minimum Viable Product version) evaluation for the Brevetto platform, based on the implemented repository, the automated test evidence, and the quality documentation produced during the sprint.

The evaluation focuses on the functionality committed for Sprint 2 — iterating and improving the document pipeline from extraction through classification, human validation, and organization in the digital record — together with the available verification evidence and the use of Git and the project repository.

---

## Sprint 2 Scope

Sprint 2 delivered eight Must-have user stories that complete the document life cycle from processing to organized storage in the contract record:

| User Story | Capability | Epic | Points | MVP Status |
|---|---|---|---|---|
| US-010 | Extract text from document (OCR / multimodal extraction) | Document Processing | 5 | Implemented and tested |
| US-011 | Process multiple documents in a single operation (batch) | Document Processing | 5 | Implemented and tested |
| US-012 | Analyze document content | Document Classifying | 5 | Implemented and tested |
| US-013 | Identify related contract | Document Classification | 5 | Implemented and tested |
| US-014 | Classify document type | Document Classification | 5 | Implemented and tested |
| US-015 | Validate document classification (Human-in-the-Loop) | Document Classification | 3 | Implemented and tested |
| US-016 | Store document in contract record | Record Management | 3 | Implemented and tested |
| US-017 | Organize digital records | Record Management | 3 | Implemented and tested |

Total committed: **34 story points** across three epics.

Beyond the committed stories, the repository `CHANGELOG.md` records additional delivered capabilities that reinforce the Sprint 2 pipeline: advanced search and filters, document-expiration alerts, demonstration seed data, bulk record export (ZIP), a global audit module, executive metrics, the tenant/client portal, and a corporate visual redesign.

---

## Functional Compliance

### Evaluation question

**Were the user stories planned for Sprint 2 implemented correctly in the MVP?**

### Assessment

**Yes. The eight committed stories are implemented and verified through automated tests, with no confirmed defects.**

The MVP implements an end-to-end document pipeline:

- **Extraction (US-010):** `GeminiExtractor.extract()` sends the stored file bytes to Google Gemini and returns structured information (contract number, client identification, document type, dates, summary, confidence). The `documents.process_document_content` Celery task orchestrates reading, extraction, and the intermediate `PROCESANDO` state. A configurable fallback model handles saturation (503/429), and authentication errors route straight to review without wasteful retries.
- **Batch (US-011):** `POST /api/v1/documents/batch-upload/` registers several scanned documents in one operation; all files are validated before any is registered, each gets a unique sequential filing number and its own processing task, and a failure in one document does not stop the others.
- **Analysis and classification (US-012, US-013, US-014):** `apply_classification()` identifies the document type (mapped to the `DocumentType` catalog) and resolves the related contract by exact number or by the client's normalized identification, reporting `none` or `ambiguous` when appropriate.
- **Human validation (US-015):** documents below the 0.85 confidence threshold, or with unresolved/ambiguous contracts, go to the `pending-review/` inbox; a reviewer confirms or corrects the suggestion through the `validate/` action before archiving.
- **Storage and organization (US-016, US-017):** a validated document is stored in the contract's `DigitalRecord`; the expediente endpoint returns the record's documents in chronological order, filterable by document type and category.

Every delivered functionality has at least two automated tests (a happy path and an alternative flow), as required by the Sprint 2 master document. Details are in [Test Case Design - Sprint 2](Test-Case-Design-Sprint-2) and [Test Execution - Sprint 2](Test-Execution-Sprint-2).

### Note on US-015 (classification validation)

Classification validation is implemented as a server-side confirm/correct action (`validate/`), not as a separate client-side draft with an explicit cancel step. The guarantee required by the story — an unconfirmed or invalid change is not applied and the previous classification is preserved — is implemented and tested. A dedicated draft/cancel UI flow, if desired for the final product, is a follow-up backlog item.

---

## Technical Development Management

### Evaluation questions

**Were the development tools, such as Git, used appropriately?**

**Does the repository contain all code corresponding to the MVP?**

### Assessment

The repository uses Git for source control and contains the full application implementation together with the infrastructure, test, and documentation artifacts needed to review the Sprint 2 MVP.

The development workflow uses:

- Git branches for isolated work and Pull Requests targeting `main`.
- A GitHub Actions CI pipeline (`.github/workflows/ci.yml`) that runs on every Pull Request: frontend (lint, typecheck, build), backend (`manage.py check` + `pytest -q` against PostgreSQL, Redis, and MinIO service containers), infrastructure (`docker compose config`), and security (`pip-audit`, `npm audit`).
- Docker Compose for PostgreSQL 16, Redis 7, MinIO, backend, Celery worker, and frontend.
- Django REST Framework for the API, Celery for asynchronous processing, and Google Gemini for extraction.
- pytest and pytest-django for automated verification, with Gemini mocked for deterministic tests.
- Ruff for linting and formatting; configuration in `backend/pyproject.toml`.

The repository contains the MVP implementation and its supporting assets:

| Area | Repository content |
|---|---|
| Backend | Django project, domain models, serializers, views, services (`ai_extraction`, `classification`, `ingestion`, `storage`, `export`, `metrics`, `expirations`), Celery tasks, migrations, and tests in `apps/{core,documents,portal,customer}`. |
| Frontend | Next.js application: login, admin dashboard, upload, split-screen review, contracts/expediente, document detail, audit, tenant portal, and client portal ("Mi Portal"). |
| Persistence and storage | PostgreSQL configuration, Django migrations (including AuditLog immutability triggers), MinIO/S3 integration, and Docker Compose setup. |
| Quality assurance | Automated test suite, CI workflow, Ruff configuration, and the Sprint 2 wiki pages for test design, execution, and automated test execution. |
| Project documentation | `CHANGELOG.md` and the project wiki (architecture, API, database, AI pipeline, CI, static analysis, security). |

The repository therefore contains the implementation and supporting assets required to build, run, test, and review the Sprint 2 MVP within the documented environment.

---

## Test Evidence Summary

Execution performed on 2026-11-04 (see [Automated Test Execution](Automated-Test-Execution) and [Test Execution - Sprint 2](Test-Execution-Sprint-2)).

| Metric | Result |
|---|---|
| User stories delivered (committed) | 8 (US-010 to US-017) |
| Sprint 2 test cases designed and executed | 40 (TC-046 to TC-085) |
| Full backend suite | 246 passed, 1 skipped (live-Gemini integration) |
| Confirmed failed executions | 0 |
| Confirmed defects | 0 |
| Total code coverage (`apps/`) | 96% (4431 statements, 195 missing) |
| Pipeline module coverage | `tasks.py` 100%, `ai_extraction.py` 99%, `classification.py` 96%, `ingestion.py` 94% |
| Static analysis (Ruff) | `All checks passed!`; 85 files already formatted |
| Main test tools | pytest, pytest-django, pytest-cov, Docker Compose |
| External AI calls in tests | 0; mocked for deterministic execution |

Reproduce locally:

```powershell
# repository root
docker compose up -d db
# backend/
pip install -r requirements-dev.txt
pytest -q
pytest --cov=apps --cov-report=term-missing -q
ruff check .
```

---

## Pending Items and Technical Debt

The following items are identified as follow-up backlog work rather than confirmed defects:

- **US-015 draft/cancel UI:** an explicit client-side "cancel correction" flow is not implemented; the server-side confirm/correct guarantee is covered instead.
- **Ruff and mypy in CI:** currently run locally before each Pull Request; their addition to the CI workflow is tracked in [Continuous Integration](Continuous-Integration) and [Static Code Analysis](Static-Code-Analysis).
- **Frontend automated tests:** the frontend is verified through lint, type checking, and build; a dedicated automated frontend test suite is not yet in place.
- **Live-integration execution:** the real Gemini integration test runs only with `BREVETTO_RUN_INTEGRATION=1` to avoid consuming API quota in the default suite.
- **Sprint 1 carry-over gaps:** registration cancellation/draft state and required-metadata rules remain documented gaps from Sprint 1 (see [Sprint 1 MVP](Sprint-1-MVP)).

---

## MVP Conclusion

The Sprint 2 MVP delivers a complete, tested document pipeline for Brevetto: extraction, batch processing, content analysis, contract identification, type classification, human validation, storage in the contract record, and organized retrieval of the digital record.

All eight committed user stories (US-010 to US-017) are implemented, and all 40 designed Sprint 2 test cases pass with no confirmed defects. The full backend suite remains green (246 passed, 1 intentionally skipped) with 96% coverage, and static analysis reports no findings. The repository contains the implementation, test assets, infrastructure configuration, and quality documentation required to review and run the MVP.

The remaining items are documented as follow-up backlog work and do not represent missing committed functionality.

---

## References

- [Test Case Design - Sprint 2](Test-Case-Design-Sprint-2)
- [Test Execution - Sprint 2](Test-Execution-Sprint-2)
- [Automated Test Execution](Automated-Test-Execution)
- [Automated Testing Strategy](Automated-Testing-Strategy)
- [Continuous Integration](Continuous-Integration)
- [Static Code Analysis](Static-Code-Analysis)
- [Sprint 1 MVP](Sprint-1-MVP)
- Repository: backend `apps/{core,documents,portal,customer}`, `.github/workflows/ci.yml`, `docker-compose.yml`, `CHANGELOG.md`.
